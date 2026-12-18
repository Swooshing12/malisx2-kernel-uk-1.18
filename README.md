malisx2

An experimental Vulkan driver for Arm Mali GPUs that communicates with Arm's kbase kernel driver, built on Mesa's shared Vulkan runtime.

MaliSX2 provides an alternative Vulkan implementation for Android emulators supporting custom GPU drivers, including "ARMSX2" (https://github.com/ARMSX2/ARMSX2), ARMSX3, Dolphin, Eden, hakuX and Vita3K-Plus.

This fork focuses on vendor-specific KBase compatibility, particularly UK 1.18 kernels used by MediaTek devices. Development primarily targets the Mali-G610 MC6 GPU on the MediaTek Dimensity 8100.

Android driver packages are available through the "releases page" (https://github.com/bmdhacks/malisx2/releases). Panthor and Panfrost kernel drivers are not supported.

Supported GPUs

Mesa architecture| GPUs| Frontend| Vulkan| Tested on
v7| Mali-G31, G51, G52, G76| Job manager| 1.1| G52
v9| Mali-G57, G68, G77, G78, G78AE| Job manager| 1.3| G57
v10| Mali-G310, G510, G610, G710| Command stream| 1.3| G610 MC6 (experimental)
v11| Mali-G615, G715| Command stream| 1.3| G615
v12| Mali-G620, G720| Command stream| 1.3| G720

Midgard, arch 6 Bifrost (G71, G72) and arch 13+ are not supported.

Shaders are compiled using Mesa's Kraid compiler (Bifrost compiler on v7).

KBase UK 1.18 compatibility

This fork includes experimental compatibility adaptations for vendor-modified KBase implementations.

Operation| Adaptation| Status
"MEM_ALLOC_EX"| Fallback to "MEM_ALLOC"| Experimentally working
"CS_TILER_HEAP_INIT"| Fallback to UK 1.13 format| Experimentally working
"CS_QUEUE_GROUP_CREATE"| 40-byte / 112-byte format compatibility| Under investigation

Test device

Component| Configuration
Device| POCO X4 GT
SoC| MediaTek Dimensity 8100
GPU| Mali-G610 MC6
Android| 14 / HyperOS 2
Kernel| 5.10.209
KBase interface| UK 1.18

Vulkan device initialization is currently blocked by "CS_QUEUE_GROUP_CREATE".

Building

The driver builds against the Mesa sources pinned in "meson.build", from "bmdhacks/armsx2-turnip" (https://github.com/bmdhacks/armsx2-turnip).

Requirements: Meson >= 1.7, Ninja, Rust >= 1.85, Bindgen >= 0.71.1 and Python 3 with Mako and PyYAML.

Android (arm64, API 29)

Uses Android NDK r28c (28.2.13676358).

meson setup build-android --cross-file cross/android-aarch64.ini
ninja -C build-android
llvm-strip -o libvulkan_malisx2.so build-android/src/libvulkan_malisx2.so

Android packages contain "libvulkan_malisx2.so" and "meta.json" inside a ZIP archive.

Measurement

Set "MALISX2_MEASURE" (or Android property "debug.malisx2.measure") to enable driver instrumentation:

"timing", "draws", "csf", "both", "shaders", "cpuprof" or "overlap".

Rules

- No decompiled code or proprietary Arm binaries.
- License: MIT ("LICENSE").
- Mesa retains its own licenses.
