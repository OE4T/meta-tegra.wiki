As of 16 Dec 2023, the `wip-l4t-r36.2.0-dp` branch supports JetPack 6.0 DP/L4T R36.2.0.  This is a **Developer Preview** release of
JetPack and Jetson Linux, and is not suitable for production use.  The branch is considered work in progress, and is subject to major
changes, rebasing, and eventual deletion from the repository (expected after the GA release of JetPack 6.0).

# Changes from L4T R35.3.1/JetPack 5.1.1

See the release notes in the NVIDIA documentation for this release for information on new and updated features:
* [Jetson Linux R36.2 page](https://developer.nvidia.com/embedded/jetson-linux-r362)
* [JetPack 6.0 DP page](https://developer.nvidia.com/embedded/jetpack-sdk-60dp)

## Machine changes

L4T R36.x supports **only** Jetson Orin modules and development kits.  Support for Jetson Xavier modules has been removed.

## BSP changes

Updates in this release, as they apply to OE/Yocto builds, are mainly fixes and improvements to the existing boot firmware and low-level libraries.

For multimedia support, the deprecated `nvbuf_utils` library was removed in this release.

### Kernel changes

The 5.10+Android-based kernel has been replaced with a 5.15-based kernel from Ubuntu 22.04.  Jetson-specific drivers and device trees have been moved out of the kernel source tree and are now built separately. This change allows for the replacement of the NVIDIA-provided, Ubuntu-derived base kernel with other upstream kernels; see the L4T documentation and release notes for more information. 

## JetPack changes

Many of the JetPack packages have been updated, including CUDA (to 12.2).  See the JetPack release notes for more information.

## DeepStream SDK

The DeepStream SDK has been updated to version 6.4. As of 16 Dec 2024, the recipe in the [meta-tegra-community](https://github.com/OE4T/meta-tegra-community) repo has _not yet_ been updated.

# Other Notes

* There are several known issues documented in the release notes, which are worth reviewing.
* NVIDIA states that security features (secure boot, etc.) are **not** supported in the Developer Preview.
* The NVIDIA Developer Forum already has several threads about other issues.