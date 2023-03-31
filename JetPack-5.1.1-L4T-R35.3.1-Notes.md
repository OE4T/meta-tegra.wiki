**WORK IN PROGRESS** see PR [#1211](https://github.com/OE4T/meta-tegra/pull/1211)

# Changes from L4T R35.2.1/JetPack 5.1.0

See the release notes in the NVIDIA documentation for this release for information on new and updated features:
* [Jetson Linux R35.3.1 page](https://developer.nvidia.com/embedded/jetson-linux-r3531)
* [JetPack 5.1.1 page](https://developer.nvidia.com/embedded/jetpack-sdk-511)

## Machine changes

L4T R35.3.1 adds support for the Jetson Orin Nano developer kit. Machine configurations `jetson-orin-nano-devkit` and `jetson-orin-nano-devkit-nvme` have been added to the layer to build images for use of the kit with SDcard and NVMe storage.  These configurations should also be usable as a starting point for a custom machine based on one of the Orin Nano production modules.

## BSP changes

Other than the new hardware support no major changes to the layer for the BSP update.

### Kernel changes

No major updates to the kernel, which is still based on 5.10.104.

## JetPack changes

* New versions of VPI and Nsight.

## DeepStream SDK

DeepStream SDK updates usually lag new JetPack releases.  Will update if/when a new version is released that supports JetPack 5.1.1.

# Other Notes

* The Orin Nano omits the hardware video encoder present in other Jetson models.  Don't try to use the NVIDIA-specific gstreamer plugins for video encoding on that platform; stick to the software-based plugins.

# Known Issues
There are some known issues with the JetPack 5 integration.  See [this issues list](https://github.com/OE4T/meta-tegra/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22JetPack+5%22) for the current status.  Any help with resolving these issues would be appreciated!
