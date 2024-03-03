As of 03 Mar 2024, the `wip-l4t-r35.5.0` branch supports JetPack 5.1.3/L4T R35.5.0.  This is a work in progress.

# Changes from L4T R35.4.1/JetPack 5.1.2

See the release notes in the NVIDIA documentation for this release for information on new and updated features:
* [Jetson Linux R35.5.0 page](https://developer.nvidia.com/embedded/jetson-linux-r3550)
* [JetPack 5.1.3 page](https://developer.nvidia.com/embedded/jetpack-sdk-513)

## Machine changes

No new machines in this release.

## BSP changes

Updates in this release, as they apply to OE/Yocto builds, are mainly fixes and improvements to the existing boot firmware and low-level libraries.

### Kernel changes

The upstream base was updated to 5.10.192.

## JetPack changes

* VPI updated to version 2.4.8

# Other Notes

* While the NVIDIA release notes mention use of the grub loader in place of L4TLauncher for loading the OS from the UEFI bootloader, this has not been implemented or tested in the layer.  Likewise for PXE booting.