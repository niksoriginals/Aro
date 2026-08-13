# Aro

A fast, privacy-focused browser for **Windows** and **Android**, built on
Chromium and Brave Core.

This is a lean fork of [Brave Core](https://github.com/brave/brave-core):

- iOS, macOS and Linux code, patches and build wiring have been removed.
- Brave Sync (including AI Chat sync) has been removed.
- Only Windows and Android targets are supported.

## Building

### Prerequisites

- Windows 10/11 x64, or Android NDK toolchain for Android builds
- `depot_tools` on PATH
- Node.js and pnpm

### Setup

Create a `.gclient` file next to the `src` directory:

```python
solutions = [
  {
    "name": "src",
    "url": "https://github.com/brave/brave-browser",
    "custom_deps": {
      "src/brave": "file:///path/to/this/repo",
    },
    "custom_vars": {
      "checkout_nacl": False,
      "pgo_profiles": False,
      "remoting": False,
      "fuchsia": False,
    },
  },
]
target_os = ["win", "android"]
```

Then:

```bash
gclient sync --with_branch_heads
npm run init
npm run apply_patches
```

### Windows build

```bash
npm run gn -- gen out/win_x64 --args="is_official_build=false is_component_build=true symbol_level=0 enable_nacl=false enable_remoting=false enable_updater=false is_brave_origin_branded=true use_siso=true"
npm run build
```

### Android build

```bash
npm run gn -- gen out/android --args="target_os=\"android\" is_component_build=false symbol_level=0 enable_nacl=false is_brave_origin_branded=true"
npm run build -- --target_os=android
```

## Notes

- The Chromium source tree is not bundled here; `gclient sync` downloads it
  (multiple gigabytes).
- Chromium-side sync patches are intentionally left untouched.