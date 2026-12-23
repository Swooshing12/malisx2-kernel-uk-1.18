# MaliSX2 – KBase UK 1.18 compatibility (MediaTek Dimensity 8100 / Mali-G610)

Unofficial fork of [bmdhacks/malisx2](https://github.com/bmdhacks/malisx2), an experimental Vulkan driver for ARM Mali GPUs built on Mesa's shared Vulkan runtime that talks to the ARM KBase kernel driver.

This fork makes it run on **MediaTek kernels that report KBase UK 1.18** but only implement older forms of some ioctls (for example the Dimensity 8100 / MT6895). Upstream MaliSX2 failed on these kernels at `vkCreateDevice`.

## What this fork adds

| Area | Upstream 0.7.2 | This fork |
|---|---|---|
| `MEM_ALLOC_EX` missing in the kernel | Falls back to `MEM_ALLOC` (merged upstream in #114) | Same |
| `CS_TILER_HEAP_INIT` | UK 1.14+ form only | Falls back to the UK 1.13 form on `ENOTTY` |
| `CS_QUEUE_GROUP_CREATE` | UK 1.18 (40 bytes) and UK 1.19+ (112 bytes) forms | Also tries the legacy UK 1.6 form (ioctl nr 42, 32 bytes). Tries each form in turn and remembers the one the kernel accepts |
| Second `vkMapMemory` on mapped memory | `VK_ERROR_MEMORY_MAP_FAILED` | Optional patch: returns the same pointer (a tolerance beyond the Vulkan spec) |
| Viewport and scissor that do not overlap | Draws a one-pixel-wide box | Optional patch: the draw is skipped (Valhall v10+) |
| Geometry and tessellation shaders | Enabled in official packs | Optional build flag in the workflow (`poly`) |

Each form that fails is logged with its error, so an unsupported kernel shows exactly which ioctl it rejected.

## Tested

| | |
|---|---|
| Device | POCO X4 GT (22041216G) |
| SoC / GPU | MediaTek Dimensity 8100 (MT6895Z), Mali-G610 MC6 (Valhall v10) |
| Software | Android 14, HyperOS 2.0.3.0, kernel 5.10.209-android12-9 |
| Kernel interface | CSF, UK 1.18 |

- Vulkan device creation succeeds and Xbox games run in hakuX / BoxForever.
- FauxVkTest validation: all checks pass with the poly build (76 of 76).
- Not tested on any other device or kernel.

## Performance

Compared with the stock driver on the same device:

- FauxVkTest benchmark: four of five scenes are within about ±8% of the stock driver. `pipeline_barriers` is about 2.3x slower (19.5 ms vs 8.3 ms per frame); the cause is still under investigation. Poly makes no difference.
- Dolphin (Mario Kart Wii): 7-10 FPS below the stock driver in the same test.

This fork is about compatibility, not speed. The stock driver is faster in the cases above.

## Supported GPUs

The table is upstream's. This fork has only been tested on Valhall v10.

| Architecture | Upstream support | Tested in this fork |
|---|---|---|
| Bifrost v7 | Yes | No |
| Valhall v9 | Yes | No |
| Valhall v10 | Yes | Yes (Mali-G610 MC6) |
| v11 / v12 | Yes | No |

## Building

Built with GitHub Actions (see `.github/workflows`). The workflow uses Android NDK 28.2.13676358, Rust stable, bindgen 0.71.1, Meson 1.7+ and Ninja.

- `malisx2-uk118-compat-v3.patch`: the UK 1.18 compatibility changes (required).
- `malisx2-nested-map.patch`: the nested `vkMapMemory` tolerance (optional).
- `malisx2-scissor-empty.patch`: skips draws with an empty viewport/scissor (optional).
- Run the workflow with `poly` checked to also build geometry and tessellation support (builds Mesa's `mesa_clc` and `vtn_bindgen2` first).

## Installing

Download a zip from Releases and add it as a custom driver in an app that supports adrenotools-style packages (for example hakuX / BoxForever: Settings → GPU driver → Add a driver). Use the `-poly` zip if an app needs geometry or tessellation shaders.

## Notes

This is an experimental driver. Behavior and performance may vary with the GPU, the kernel and the device. The UK 1.18 changes were written with AI assistance and verified on one device. Other MediaTek kernels may differ.

## Credits and license

MaliSX2 by bmdhacks and ARMSX2 contributors. The `MEM_ALLOC` fallback was contributed upstream by AgustinLaguna (#114). Released under the same MIT license as upstream.
