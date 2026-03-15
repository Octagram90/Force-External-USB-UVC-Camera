# Universal UVC Camera Redirector (UCR)

**Device:** Pixel 8a (akita)  
**OS:** EvolutionX 15 (Android 15)  
**Root:** Magisk + Zygisk + LSPosed  

## 🚀 Technical Objective
The Universal UVC Camera Redirector (UCR) is a system-level modification designed to force an external USB UVC camera to behave as the **only** usable system camera. It effectively hides or disables all internal physical cameras (IDs 0, 1, etc.) and maps the connected UVC device to the primary system slot.

## ✨ Key Features

### 🛠️ LSPosed Redirection (Java/Kotlin)
- Intercepts `android.hardware.camera2.CameraManager` calls system-wide.
- Spoofs `getCameraIdList()` to return only ID "0".
- Modifies `CameraCharacteristics` (LENS_FACING_EXTERNAL) for ID "0" to ensure compatibility with 3rd-party apps like WhatsApp, Instagram, and Zoom.

### 🛡️ Zygisk Native Masking (C++/Native)
- Utilizes **ShadowHook** for high-performance native library hooking.
- Intercepts `libcamera_client.so` (native layer) to block internal camera initialization.
- Optimized for **Android 15** with support for **16 KB memory pages**.

### 📱 Material 3 Dashboard
- Built with **Jetpack Compose** and Material 3 design principles.
- **Redirection Toggle:** Persistent switch to enable/disable the redirection engine (via DataStore).
- **UVC Status Monitor:** Real-time detection and metadata display (Vendor ID, Product ID, Manufacturer) using `UsbManager`.
- **Edge-to-Edge Support:** Fully immersive UI experience.

## 📦 Requirements
- Pixel 8a rooted with **Magisk**.
- **Zygisk** enabled in Magisk settings.
- **LSPosed (Zygisk version)** framework installed.

## 🛠️ Installation Guide

1. **Build/Obtain the Module:**
   - Locate the flashable ZIP at `dist/ucr-module.zip`.
2. **Flash the Module:**
   - Open the Magisk app -> Modules -> Install from storage.
   - Select `ucr-module.zip` and reboot the device.
3. **Configure LSPosed:**
   - Open the LSPosed Manager.
   - Find "UCR Redirector" in the modules list.
   - Enable it and ensure "System Framework" and target camera apps are selected.
4. **Final Activation:**
   - Open the "UCR Redirector" app from your launcher.
   - Connect your UVC Camera via USB.
   - Toggle **"Force UVC Redirection"** to ON.

## 📁 Project Structure
- `app/`: Source code for the LSPosed module and Management App.
- `app/src/main/cpp/`: Native Zygisk source code and ShadowHook integration.
- `magisk/`: Metadata and shell scripts for the Magisk module.
- `dist/`: Final flashable Magisk module ZIP.

---
*Developed for professional Android native system development requirements.*
