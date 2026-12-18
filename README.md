MaliSX2 — UK 1.18 Compatibility

An experimental Vulkan driver for Arm Mali GPUs (v7, v9, v10, v11 and v12) built on Mesa's Vulkan runtime and designed to communicate directly with Arm's kbase kernel driver.

MaliSX2 provides an alternative Vulkan implementation for Android devices using stock Arm Mali kernel drivers. It is designed for custom GPU driver integration in Android emulators, including ARMSX2 (PlayStation 2), ARMSX3 (PlayStation 3), Dolphin, Eden, hakuX (Xbox) and Vita3K-Plus.

This fork focuses on improving compatibility with vendor-specific KBase kernel implementations, particularly MediaTek devices reporting UK 1.18. It includes experimental compatibility adaptations for legacy memory allocation and Command Stream operations, targeting devices whose kernel interfaces differ from the upstream implementation.

The current development and testing target is the MediaTek Dimensity 8100 with Mali-G610 MC6, using the stock KBase kernel driver. Compatibility work includes fallback handling for "MEM_ALLOC_EX" and "CS_TILER_HEAP_INIT", as well as ongoing investigation of "CS_QUEUE_GROUP_CREATE".

UK 1.18 compatibility is experimental and not yet fully functional. Successful compilation and driver loading do not necessarily mean that Vulkan device initialization or game rendering will work.

Project focus

- Arm Mali GPU support through Mesa's Vulkan runtime.
- Android arm64 driver builds.
- Integration with custom GPU driver loaders in Android emulators.
- Compatibility adaptations for vendor-specific KBase UK interfaces.
- Experimental support for MediaTek KBase UK 1.18.
- Testing and debugging on Mali-G610 MC6 hardware.

Compatibility status

Component| Status
Android arm64 compilation| Working
MaliSX2 loading in hakuX / BoxForever| Working
Mali-G610 MC6 detection| Working
KBase UK 1.18 detection| Working
"MEM_ALLOC_EX" fallback to "MEM_ALLOC"| Experimentally working
"CS_TILER_HEAP_INIT" UK 1.13 fallback| Experimentally working
"CS_QUEUE_GROUP_CREATE" compatibility| Under investigation
Vulkan device creation| Not yet working on the current test device
Xbox game rendering through MaliSX2| Not yet validated

Development target

Device: POCO X4 GT (22041216G)
SoC: MediaTek Dimensity 8100 (MT6895)
GPU: Arm Mali-G610 MC6 (v10)
Kernel: Stock MediaTek KBase
Kernel interface: UK 1.18 (reported as proposed 1.20)
Android: 14 / HyperOS 2
Primary emulator target: hakuX / BoxForever

This project is under active development. Compatibility changes are tested on physical hardware before being considered functional.
