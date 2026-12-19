
# MaliSX2

Experimental Vulkan driver for ARM Mali GPUs, based on Mesa's shared Vulkan runtime and communicating with the ARM KBase kernel driver.

## Supported GPUs

| Architecture | Support |
|---|---|
| Bifrost v7 | Supported |
| Valhall v9 | Supported |
| Valhall v10 | Supported |
| v11 / v12 | Supported |

## KBase UK 1.18 Compatibility

Experimental compatibility work for MediaTek kernels reporting UK 1.18.

| Feature | Status |
|---|---|
| `MEM_ALLOC_EX` | Fallback to `MEM_ALLOC` |
| `CS_TILER_HEAP_INIT` | UK 1.13 fallback |
| `CS_QUEUE_GROUP_CREATE` | Legacy UK 1.6 fallback (32 bytes, ioctl nr 42) |

Tested on POCO X4 GT (Dimensity 8100, Mali-G610 MC6).

**Result:** Vulkan device initialization and game execution successfully tested with the experimental v3 compatibility patch.

## Compatibility Testing

Tested with FauxVkTest.

- Most compatibility checks pass.
- `compat.nested_map` currently fails because repeated `vkMapMemory` calls on an already mapped allocation return `VK_ERROR_MEMORY_MAP_FAILED`.

This behavior is under investigation. The test checks additional compatibility behavior beyond Vulkan's standard requirements.

## Building

Android ARM64 build using:

- Android NDK 28.2.13676358
- Rust stable
- Bindgen 0.71.1
- Meson 1.7+
- Ninja

The experimental UK 1.18 compatibility patch is applied through GitHub Actions.

## Notes

This is an experimental driver. Compatibility, performance and stability may vary depending on the GPU, kernel implementation and Android device.
