Experimental support for the Jetson-TX2 development kit is currently a work in progress on the `morty-l4t-r27.1` branch.

As of 24 Mar 2017:
* core-image-sato builds and boots (from SDcard)
* Wi-Fi and Bluetooth support need verification
* Camera appears to function
* gstreamer mp4 movie test fails - no video
* U-Boot not yet verified
* tegraflash support needs additional work

With the L4T R27.1 release, NVIDIA has not (yet) integrated the TX2-specific drivers and device tree files into the Linux 4.4 tree.  To simplify the build process, those separate files have been pulled into the [linux-tegra](https://github.com/madisongh/linux-tegra) repository, on the `patches-l4t-r27.1` branch.  Hopefully, this will only be temporary.

There is now quite a bit of duplication among the TK1-21.5, TX1-24.2.1, and TX2-27.1.0 recipes.  Looking for a good way to reduce that redundancy.