Last update: 23 Aug 2022

The `wip-jetpack-5-dp` branch contains recipes for content from the JetPack 5.0.1 Developer Preview (L4T R34.1.1).

~~**NOTE:** With the GA release of JetPack 5.0.2, this is branch should no longer be used, and will be deleted.  Please use the
`wip-jetpack-5-ga` branch for JetPack 5.0.2 testing.~~ JetPack 5.0.2 GA content is now in the `master` branch.  Do not use any of the `wip-jetpack-5*` branches, as they will be deleted.  See [this wiki page](https://github.com/OE4T/meta-tegra/wiki/JetPack-5.0.2-L4T-R35.1.0-Notes) for more information.

# Machines supported
Jetson AGX Xavier and Xavier NX modules/development kits are supported. AGX Orin dev kit support is present, but check the NVIDIA documentation on restrictions and limitations (e.g., no secure boot support).

# To-do list

* Recipe for OPTEE secure OS.
* Support for NVIDIA's SEI metadata additions to the nvvideo4linux2 gstreamer plugin is not being built due to a [missing header file](https://forums.developer.nvidia.com/t/jetpack-5-missing-headers-when-building-gstreamer-plugins-from-source/211371).
* Container support recipes have been updated, but support for the new limited-passthrough container mechanism still needs to be worked out.
* Mender integration needs to be reworked for UEFI.
* Testing, testing, testing.  See [this sheet](https://docs.google.com/spreadsheets/d/1EWG5QZvtWdk74gz48D4xCbegK-bsqMFJ8XOsyGdUUeI/edit#gid=1112999973) and the "Jetpack 5.0-DP L4T R34.1.0" tab for test status.
