
# malisx2

An experimental Vulkan driver for Arm Mali GPUs that communicates with Arm's **kbase** kernel driver, built on Mesa's shared Vulkan runtime.

MaliSX2 provides an alternative Vulkan implementation for Android emulators supporting custom GPU drivers, including [ARMSX2](https://github.com/ARMSX2/ARMSX2), ARMSX3, Dolphin, Eden, hakuX and Vita3K-Plus.

This fork focuses on **vendor-specific KBase compatibility**, particularly UK 1.18 kernels used by MediaTek devices. Development primarily targets the Mali-G610 MC6 GPU on the MediaTek Dimensity 8100.

Android driver packages are available through the [releases page](https://github.com/bmdhacks/malisx2/releases). On Android, install the ZIP from the emulator's custom GPU driver setting. Panthor and Panfrost kernel drivers are not supported.

---

## Supported GPUs

One library serves every GPU of the architectures it is built for, selected by the GPU's architecture when the device is created.

| Mesa architecture | GPUs | Frontend | Vulkan | Tested on |
|:---:|---|:---:|:---:|---|
| v7 | Mali-G31, G51, G52, G76 | Job manager | 1.1 | G52 |
| v9 | Mali-G57, G68, G77, G78, G78AE | Job manager | 1.3 | G57 |
| v10 | Mali-G310, G510, G610, G710 | Command stream | 1.3 | G610 MC6 (experimental) |
| v11 | Mali-G615, G715 | Command stream | 1.3 | G615 |
| v12 | Mali-G620, G720 | Command stream | 1.3 | G720 |

Midgard, arch 6 Bifrost (G71, G72) and arch 13+ are not supported.

Per-part values come from Mesa's GPU model table. Shaders are compiled using Mesa's Kraid compiler (Bifrost compiler on v7). The driver is built on Mesa's shared Vulkan runtime.

---

## KBase UK 1.18 Compatibility

This fork includes experimental compatibility adaptations for vendor-modified KBase implementations, particularly MediaTek kernels using the UK 1.18 interface.

| Operation | Compatibility adaptation | Status |
|---|---|---|
| `MEM_ALLOC_EX` | Fallback to `MEM_ALLOC` | Experimentally working |
| `CS_TILER_HEAP_INIT` | Fallback to UK 1.13 format | Experimentally working |
| `CS_QUEUE_GROUP_CREATE` | Compatibility between 40-byte and 112-byte formats | Under investigation |

### Test Device

| Component | Configuration |
|---|---|
| Device | POCO X4 GT |
| SoC | MediaTek Dimensity 8100 |
| GPU | Mali-G610 MC6 |
| Android | 14 / HyperOS 2 |
| Kernel | 5.10.209 |
| KBase interface | UK 1.18 |

`MEM_ALLOC_EX` and `CS_TILER_HEAP_INIT` successfully reach their compatibility fallbacks.

**Current limitation:** Vulkan device initialization is blocked by `CS_QUEUE_GROUP_CREATE`.

---

## Building

The driver builds against Mesa sources checked out at `mesa/`, from the `malisx2` branch of [bmdhacks/armsx2-turnip](https://github.com/bmdhacks/armsx2-turnip), at the commit pinned in `meson.build` (`mesa_commit`).

Only the sources are used; this repository's `mesa-glue/` builds the parts the driver needs.

### Requirements

- Meson >= 1.7
- Ninja
- C/C++ compiler
- Rust >= 1.85
- Bindgen >= 0.71.1
- Python 3 with Mako and PyYAML

### Host (Linux)

```bash
meson setup build
ninja -C build
```

### Android (arm64, API level 29)

Uses Android NDK r28c (28.2.13676358).

```bash
meson setup build-android --cross-file cross/android-aarch64.ini
ninja -C build-android
llvm-strip -o libvulkan_malisx2.so build-android/src/libvulkan_malisx2.so
```

The result is a Vulkan HAL module (HMI) with 16 KiB-aligned segments, needing only libc, libm, libdl and liblog.

Android emulator driver packages contain `libvulkan_malisx2.so` and `meta.json` inside a ZIP archive.

---

## Measurement

Set `MALISX2_MEASURE` (or the Android property `debug.malisx2.measure`) to enable driver instrumentation.

Available modes:

| Mode | Description |
|---|---|
| `timing` | GPU timestamps |
| `draws` | Draw instrumentation |
| `csf` | Command stream captures |
| `both` | Combined instrumentation |
| `shaders` | Shader captures |
| `cpuprof` | CPU time spent inside driver entry points |
| `overlap` | Job manager draw-job overlap monitoring (v7 and v9) |

---

## Rules

- No decompiled code or proprietary Arm binaries.
- License: MIT (`LICENSE`).
- Mesa is not part of this repository and retains its own licenses.
