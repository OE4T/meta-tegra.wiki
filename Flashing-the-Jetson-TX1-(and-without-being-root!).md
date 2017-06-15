The `tegraflash` IMAGE_FSTYPE generates a zip file that includes a `doflash.sh` script to program the bootloader, rootfs, and other necessary artifacts to the Jetson-TX1 on-board eMMC. To enable it, simply add:

    IMAGE_CLASSES += "image_types_tegra"               
    IMAGE_FSTYPES = "tegraflash"

to the end of your `local.conf` file. The script invokes the `tegraflash.py` flasher that is provided in the NVIDIA L4T package.

# USB device access
To avoid having to use `sudo` or be root to program the Jetson flash, add a udev rule to put the USB interface into a group that you belong to.  For example:
```
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0955", ATTRS{idProduct}=="7721", GROUP="plugdev"
```
install that rule in a file under `/etc/udev/rules.d` on your development host.

# Adding the tools to your PATH
The `tegraflash.py` script assumes that its supporting `tegraflash_internal.py` module and all the programs it invokes are collocated in its directory.  You can either add the `tmp/sysroots/x86_64/usr/bin` directory in your build workspace to your PATH, or a directory where you have extracted those tools from the L4T kit.  In the kit, they are located in the `Linux_for_Tegra/bootloader` directory.