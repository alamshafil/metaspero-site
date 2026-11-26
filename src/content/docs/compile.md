---
title: "Compile for Apple (iOS & macOS)"
description: "Build Metaspero from source for iOS and macOS, including CMake presets, JIT activation, and memory entitlements."
section: "compile"
tabLabel: "Apple (iOS & macOS)"
order: 1
---

## Repositories

- [alamshafil/metaspero](https://github.com/alamshafil/metaspero) - Main iOS, Android & native macOS emulator core (GPL-2.0)
- [alamshafil/fexcore-darwin](https://github.com/alamshafil/fexcore-darwin) - ARM64 Darwin JIT submodule
- [alamshafil/metaspero-site](https://github.com/alamshafil/metaspero-site) - Documentation and compatibility website
- [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5) - Upstream PS5 translation layer

## Prerequisites

- Apple Silicon Mac running macOS
- Xcode with iOS SDK installed (`xcode-select --install`)
- CMake, Ninja, glslang, and Python via Homebrew:

```bash
brew install cmake ninja glslang python
```

## 1. Clone Repository & Submodules

Clone recursively to fetch all submodules including the FEXCore Darwin JIT engine:

```bash
git clone --recursive https://github.com/alamshafil/metaspero.git
cd metaspero

# If already cloned:
git submodule update --init --recursive
```

MoltenVK is fetched automatically for Apple platforms, and FFmpeg is built from source for iOS.

## 2. Compiling for iOS

Build with the `ios` preset without code signing so it can be signed during sideloading:

```bash
cmake --preset ios
cmake --build --preset ios -- \
  CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO
```

Package the compiled app bundle into a sideloadable IPA:

```bash
mkdir -p _Build/xcode/Payload
cp -R _Build/xcode/frontend/swift/Release-iphoneos/Metaspero.app _Build/xcode/Payload/
cd _Build/xcode
zip -r -q Metaspero.ipa Payload
rm -rf Payload
```

Or build directly in Xcode:

```bash
cmake --preset ios
open _Build/xcode/Metaspero.xcodeproj
```

Select the Metaspero scheme, choose your connected iOS device, and press Cmd+R.

## 3. Compiling for macOS (Native ARM64)

This fork runs natively on Apple Silicon using FEXCore dynamic binary translation rather than Rosetta 2.

Build the native macOS SwiftUI app:

```bash
cmake --preset macos-swiftui
cmake --build --preset macos-swiftui
```

Build the CLI binary and run tests:

```bash
cmake --preset macos-arm64-fex
cmake --build --preset macos-arm64-fex
ctest --test-dir _Build/macos-arm64 --output-on-failure
```

Or open in Xcode:

```bash
cmake --preset macos-swiftui
open _Build/xcode-mac/Metaspero.xcodeproj
```

## CMake Presets

| Preset | Description |
| --- | --- |
| `ios` | iOS device (arm64) Release build |
| `ios-debug` | iOS device (arm64) Debug build with tracing |
| `macos-swiftui` | macOS native ARM64 SwiftUI application |
| `macos-arm64-fex` | macOS native ARM64 CLI and test harness |
| `macos` | macOS x86_64 build under Rosetta 2 (upstream compatibility) |

## 4. Running with JIT on iOS

iOS requires an attached debugger for JIT compilation permissions:

1. Connect LocalDevVPN on your device.
2. Open StikDebug, select Metaspero, and run the `universal.js` script.
3. Return to Metaspero and verify JIT status shows Active before launching a game.

## 5. Memory Entitlement & Jetsam Protection

By default, iOS Jetsam limits standard apps to roughly 2 GB to 3 GB of RAM. The app includes the increased memory limit entitlement in `src/ios_jit.entitlements`:

```xml
<key>com.apple.developer.kernel.increased-memory-limit</key>
<true/>
<key>get-task-allow</key>
<true/>
```

An in-app toast alerts you when device memory pressure approaches the Jetsam kill threshold.

## 6. Sideloading & Game Files

Install the IPA via AltStore, SideStore, or TrollStore. Place decrypted game directories in application storage using the iOS Files app:

```text
On My iPhone / Metaspero / [TitleID] /
```

Folders must contain `eboot.bin` (or `main.elf`), `param.json`, and assets.
