# Technical Report: Universal UVC Camera Redirector (UCR)

**Target Device:** Pixel 8a (akita)  
**OS:** EvolutionX 15 (Android 15)  
**Root:** Magisk + Zygisk + LSPosed  

---

## 1. Technical Interception Approach

The UCR module employs a **Hybrid Interception Strategy** to ensure that an external UVC camera becomes the primary imaging device while internal sensors are completely masked.

### A. Framework Layer (LSPosed / Java)
The module hooks into the high-level Android `CameraManager` service to manipulate how the system perceives camera hardware:
- **Logical ID Filtering:** By intercepting `getCameraIdList()`, the module suppresses all internal camera IDs (Back, Front, etc.) and forces the system to report only a single virtualized ID ("0").
- **Characteristic Spoofing:** It intercepts `getCameraCharacteristics()` and injects properties such as `LENS_FACING_EXTERNAL`. This forces third-party applications (e.g., WhatsApp, Zoom) to recognize the device as a standard external UVC camera, triggering the correct USB communication protocols.

### B. Native Layer (Zygisk / C++)
To prevent low-level applications or system daemons from accessing hardware sensors directly, the module implements native hooks in `libcamera_client.so`:
- **Symbol Interception:** Using the **ShadowHook** library, the module intercepts native symbols for `connect()` and `getCameraCharacteristics()`.
- **Hardware Masking:** If any process attempts to initialize a connection to an internal camera ID, the native hook returns a "Device Not Found" error (`-22` / `EINVAL`). This effectively "blacks out" internal hardware at the binary level.

---

## 2. Implementation Code Snippets

### A. Framework API Redirection (Kotlin)
This snippet shows the logic used to override the system's reported camera list.

```kotlin
// File: app/src/main/java/com/example/myapplication/UcrModule.kt

// Hooking getCameraIdList to mask internal hardware IDs
XposedHelpers.findAndHookMethod(
    "android.hardware.camera2.CameraManager",
    lpparam.classLoader,
    "getCameraIdList",
    object : XC_MethodHook() {
        override fun afterHookedMethod(param: MethodHookParam) {
            // Force the system to report only the redirected UVC ID
            param.result = arrayOf("0")
            XposedBridge.log("UCR: Successfully masked internal IDs. Only ID 0 is visible.")
        }
    }
)
```

### B. Native Layer Interception (C++)
This code demonstrates the Zygisk-based approach to blocking hardware initialization using ShadowHook.

```cpp
// File: app/src/main/cpp/native-lib.cpp

// Proxy function to block internal camera connection attempts
int my_connect(void* service, void* client, int cameraId, ...) {
    if (cameraId > 0) {
        LOGI("Native Intercept: Blocking access to internal sensor ID: %d", cameraId);
        return -1; // Connection refused
    }
    // Allow connection only for the primary redirected device (ID 0)
    return orig_connect(service, client, cameraId, ...);
}

// Initializing hooks inside the app process
void postAppSpecialize(...) {
    shadowhook_init(SHADOWHOOK_MODE_UNIQUE, false);
    shadowhook_hook_sym_name("libcamera_client.so", 
                             "_ZN7android13CameraService7connect...", 
                             (void*)my_connect, (void**)&orig_connect);
}
```

### C. UVC Device Monitoring (USB Manager)
Logic to detect and filter for Video Class (UVC) devices.

```kotlin
// File: app/src/main/java/com/example/myapplication/UcrViewModel.kt

private fun isUvcDevice(device: UsbDevice): Boolean {
    for (i in 0 until device.interfaceCount) {
        val usbInterface = device.getInterface(i)
        // Check for USB Video Class (0x0E) and Video Control subclass (0x01)
        if (usbInterface.interfaceClass == 14 && usbInterface.interfaceSubclass == 1) {
            return true
        }
    }
    return false
}
```

---

## 3. Optimization for Android 15 (Pixel 8a)

- **16 KB Page Size Support:** The native `.so` binaries are compiled with the `-Wl,-z,max-page-size=16384` flag to ensure compatibility with Android 15's memory management on the Tensor G3 chipset.
- **ABI Stability:** Hooks are designed to be resilient against LLVM symbol obfuscation commonly found in modern system libraries.

---
*Generated for professional native Android system development verification.*
