---
title: "Compile for Android (ARM64 APK)"
description: "Build the Metaspero Android APK from source with the android-arm64 preset, NDK, Skip, and Gradle."
section: "compile"
tabLabel: "Android"
order: 2
---

## Repositories

- [alamshafil/metaspero](https://github.com/alamshafil/metaspero) - Main iOS, Android & native macOS emulator core (GPL-2.0)
- [alamshafil/fexcore-darwin](https://github.com/alamshafil/fexcore-darwin) - ARM64 JIT submodule for Darwin and Android
- [alamshafil/metaspero-site](https://github.com/alamshafil/metaspero-site) - Documentation and compatibility website
- [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5) - Upstream PS5 translation layer

## Prerequisites

- macOS (Apple Silicon) or Linux build host
- Android NDK r28+ and Android SDK (API 35+)
- JDK 17+
- Swift 6+ with the Skip toolchain
- CMake, Ninja, and Python

```bash
brew install cmake ninja python skip
export ANDROID_NDK_HOME=$HOME/Library/Android/sdk/ndk/28.2.13676358
```

On Linux, install the equivalent packages and point `ANDROID_NDK_HOME` at your NDK installation.

## 1. Clone Repository & Submodules

Clone recursively to fetch all submodules including the FEXCore JIT engine:

```bash
git clone --recursive https://github.com/alamshafil/metaspero.git
cd metaspero

# If already cloned:
git submodule update --init --recursive
```

FFmpeg is cross-compiled with the NDK, and libadrenotools is used for custom Vulkan driver loading.

## 2. Compiling for Android (ARM64 APK)

The Android port uses the same FEXCore core and the shared SwiftUI UI, transpiled to Kotlin and Jetpack Compose by the Skip toolchain. A JNI bridge connects the Compose host to the native core, and rendering uses native Vulkan.

Set the NDK path, configure the Android preset, and build the complete APK target:

```bash
export ANDROID_NDK_HOME=$HOME/Library/Android/sdk/ndk/28.2.13676358
cmake --preset android-arm64
cmake --build _Build/android-arm64 --target kyty_android_apk
```

The generated APK is located at:

```text
frontend/android/app/build/outputs/apk/debug/app-debug.apk
```

Install it to a connected device with:

```bash
adb install -r frontend/android/app/build/outputs/apk/debug/app-debug.apk
```

Android requires a 64-bit ARM64 device running Android 12+ with Vulkan 1.3. Snapdragon 8 Gen 2 or newer and 12 GB RAM are recommended. Custom Adreno drivers (e.g. Mesa Turnip) can be loaded through libadrenotools.

## CMake Presets

| Preset | Description |
| --- | --- |
| `android-arm64` | Android (arm64-v8a) Release build with JNI, native libs, Skip AAR, and Gradle APK |

## 3. Memory & Storage

Android kernels vary between 39-bit and 48-bit virtual addressing. The emulator probes the address space at startup and reports process resident memory in the in-game performance HUD.

Use the in-app directory picker to grant access to a decrypted game folder on internal storage. The app also includes a virtual gamepad for touch controls.

## 4. Sideloading & Game Files

Install the APK with `adb`, then grant storage access and select a decrypted game folder through the in-app directory picker:

```bash
adb install -r frontend/android/app/build/outputs/apk/debug/app-debug.apk
```

```text
/storage/emulated/0/Games/[TitleID]/
```

Folders must contain `eboot.bin` (or `main.elf`), `param.json`, and assets.
