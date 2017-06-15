This total-beginner's guide will walk you through the process of flashing your newly-generated image to the Jetson TX1!

* Before we begin, you'll need to generate your image with some extra settings. Add the following lines to the `local.conf` in your build directory:

        IMAGE_CLASSES += "image_types_tegra"               
        IMAGE_FSTYPES = "tegraflash"

  This will generate an additional flashing script along with the image that we'll use to program the bootloader, rootfs, and other necessary artifacts to the Jetson-TX1 on-board eMMC. While you're generating the image with these new settings, feel free to continue on to the next step (or go get a soda or something).

* We'll secondly need the Linux For Tegra drivers from NVIDIA. They usually refer to the drivers by the rather contrived acronym "L4T", but that's okay because they're probably fine human beings. [You can find a download list of available versions here.](https://developer.nvidia.com/embedded/linux-tegra-archive) This guide has been tested with "Jetson TX1 R24.1 - May 2016." Download the drivers and extract them to wherever is convenient, and you'll now have a directory called `Linux_for_Tegra`

* Bitbake should have now made a new zip file called `<image-type>-jetson-tx1.tegraflash.zip` in the output directory. Extract this to somewhere else that's convenient. 

* Now, we'll need to do something about our PATH. In `Linux_for_Tegra/bootloader` is a (rather monolithic) script of interest called `tegraflash.py`. This script assumes that its supporting `tegraflash_internal.py` module and all the programs it invokes are located in its directory.  You can either add the `tmp/sysroots/x86_64/usr/bin` directory in your build workspace to your PATH, or a directory where you have extracted those tools from the L4T kit. Alternatively, you can opt for the bozo option like I did and copy all of the contents of the bitbake zip into `Linux_for_Tegra/bootloader`, but some expert somewhere would probably tell you that that isn't recommended.

* Now, make sure the board is plugged in and powered on before continuing. 

* Plug a mico-USB cable into the board's USB0 port and connect it to your host machine. 

* On your board, while holding the recovery button (REC), press reset (RST) to boot into recovery mode. You'll see the lights briefly flash off and on. 

* Now, simply `sudo ./doflash.sh`, wait for it to do its thing, and voila! The script will cold-reboot the Jetson, and you've got a hot new image flashed! 
  * **Note**: Depending on your python configuration, you may need to modify the second lind of `doflash.sh` from something like `tegraflash.py --bl cboot.bin...` to `python tegraflash.py --bl cboot.bin...`

## Flashing without root access
To avoid having to use `sudo` or be root to program the Jetson flash, add a udev rule to put the USB interface into a group that you belong to.  For example:
```
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0955", ATTRS{idProduct}=="7721", GROUP="plugdev"
```
install that rule in a file under `/etc/udev/rules.d` on your development host.

