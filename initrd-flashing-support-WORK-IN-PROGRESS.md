Notes on extending support for flashing Jetson devices that boot from external storage media (NVMe, USB).

Branch with work in progress is at [wip-initrd-flashing](https://github.com/OE4T/meta-tegra/tree/wip-initrd-flashing). This is based off the master branch and JetPack 5.

Last update: 23 Dec 2022

* The branch currently supports t194 (Xavier) and t234 (Orin).
* For building, the `libusbgx` recipe must be available (from the meta-oe layer).
* You should disable auto-mounting of filesystems on USB mass-storage devices on your host. On Ubuntu 22.04, you can do this in Settings, under "Removable Media", checking the "Never prompt or start programs on media insertion" box.
  * The command line option `gsettings set org.gnome.desktop.media-handling automount-open false` may also be used to disable this.
* Having the `bmap-tools` package installed on your host speeds up writing the partitions (but requires `sudo`).
* Having a serial console connection to your Jetson is strongly recommended.

New since 16 Dec 2022:
* The `abootimg` command is no longer required.
* The `doflash-initrd.sh` script is no longer generated.  Instead, use `./initrd-flash` to initiate the flashing sequence.
* The external flash layouts used by the stock L4T initrd flashing process are now supported by default.
* The `BootOrderXXXX` DTB overlays are no longer required.
* Boot device (SPI/mmcblk0bootX) programming is now performed on the target device, and runs in parallel with the host writing the rootfs device.
* The process has been tested with a secured/fused device, using `-u` and `-v` options during flashing, as well as having the boot binaries signed during the build (via the `TEGRA_SIGNING_ARGS` setting).

Tested so far:
* jetson-xavier-nx-devkit-emmc with NVMe
* Secured/fused jetson-xavier-nx-devkit-emmc with USB stick 
* jetson-agx-orin-devkit with NVMe
* jetson-agx-orin-devkit with USB stick
* jetson-agx-xavier-devkit with USB stick
* jetson-xavier-nx-devkit boot to sdcard.
* Some of the above, flashing to the internal eMMC using the initrd-based flasher

For updates/discussion/comments, please use [this room in the OE4T Gitter](https://gitter.im/OE4T/initrd-flashing).

# Build configuration

No configuration is required if you just want to use initrd flashing and still keep your rootfs on the Jetson's internal storage device. You only need to add a configuration setting if you want to configure your system to have its rootfs (`APP` partition) on an external storage device.  To do that, add a line to your `local.conf` such as:
```
TNSPEC_BOOTDEV:jetson-xavier-nx-devkit-emmc = "nvme0n1p1"
```

* If trying this out with a different Jetson device, use the MACHINE name for the override in the above.
* If trying USB storage instead of NVMe, use `sda1` as the boot device, instead of `nvme0n1p1`.
* If using the `jetson-xavier-nx-devkit` (non-emmc version) specify `TNSPEC_BOOTDEV:jetson-xavier-nx-devkit = "mmcblk1"`.

# Flashing after build

1. Put the Jetson device into recovery mode and connect it to your host via the USB OTG port.
2. Unpack the `tegraflash` tarball into an empty directory.
3. `cd` to that directory and run `./initrd-flash` (using `sudo` if necessary) to start the flashing process.

The script:
1. Uses the RCM boot feature to download a special [initrd and kernel](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/images/tegra-initrd-flash-initramfs.bb) that sets up the device as a USB mass storage gadget.
2. Waits for the USB storage device to appear on the host, then copies in the bootloader files and a command sequence for the target that instructs it to start the boot device update, and tells it which storage device(s) should be exported to the host for writing.
3. The script then calls on `make-sdcard` to write to storage device(s).  This happens in parallel with the target programming the boot device.
4. The script then waits for the target to export another storage device to report its final status and the logs generated on the target. The script copies the device logs into a subdirectory.  When finished, it releases the storage device, and the target reboots automatically.


# Yet to do
* More cleanup of the initrd scripts used for running the USB gadget, and maybe provide some easy customization hooks.
* ~~Allow for a separate flash layout for the external device, rather than just splitting the default layout, to make it easier to switch back and forth for development purposes.~~ **done**
* ~~Look into renaming/refactoring the host-side scripts (e.g., `make-sdcard.sh`), and possibly switching from dynamically generating the `doflash-initrd.sh` to something a bit more static.~~ **done**
* ~~Verify the process works with a secured device, even with pre-signed binaries.~~ **done**
* ~~Come up with a better way to exclude the boot order DTB overlay when RCM-booting (on t234) than the current hack in the helper script.~~ No longer required 
* ~~Revisit the use of normal USB flashing for programming the bootloaders.~~ **done** Boot device programming happens on the target
* Eliminate the layer dependency on meta-oe, either by pulling a copy of the `libusbgx` recipe into the layer, or using a script to manipulate the gadget configuration.
* ~~Eliminate the dependency on having `abootimg` installed to manipulate the initrd image, or at least make it optional... We could build in the necessary kernel command line arguments for initial flashing by default, perhaps.~~ **done**
* Look at back-porting to the R32.7 branches

# Possible future enhancements
* Develop the kernel/initrd used here into a more general "recovery" image, and/or applied for cross-version OTA updates, although the specific use cases will probably require something a bit different and need more customization.
* See if something could be done to automate setup when using LUKS encryption.  Direct formatting and partition writing from the host isn't really an option there.  A hybrid approach (formatting and cryptsetup done on the device, then exporting the encrypted partitions via USB) should be workable.

# How it works

* The helper scripts now support an `--external-device` option that passes appropriate options to `tegraflash.py` (needed since one of the BCTs appears to include information the external storage device for the boot chain to work), and an `--rcm-boot` option to allow direct download/execution of a kernel+initrd image.
* The SDcard-related support in the `nvflashxmlparse` and `make-sdcard` scripts was generalized to distinguish between the 'boot' device and any 'rootfs' device.  The `make-sdcard` script also gets a new `--serial-number` option for locating the device to write to by the serial number attribute advertised by the USB gadget.
* The [tegra-flash-init](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/initrdscripts/tegra-flash-init_1.0.bb) recipe was added to install a minimal init script for the flashing kernel, which sets up a USB mass storage gadget for the device to be flashed (passed to it via the kernel command line).  The serial number advertised by the gadget is the one populated in the device tree by the bootloaders (and matches the one in the CVM EEPROM).
* The [initrd-flash](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-bsp/tegra-binaries/tegra-helper-scripts/initrd-flash.sh) script and the flashing kernel/initrd are added to the tegraflash package to drive the process.  The ECID (unique ID) of the SoC is extracted during initial RCM contact and used to locate the correct `/dev/sdX` device for the partition writing.
* A `find-jetson-usb` script has been added to wait for the appearance of the Jetson (in recovery mode) on the host USB bus.

# Notes
* RCM booting on T194 platforms bypasses the UEFI bootloader, directly loading the kernel from nvtboot.  This means that the kernel/initrd does not have access to any EFI variables.  UEFI *is* used in the RCM boot chain on T234 platforms.

# Comparison with stock L4T initrd flashing
* OE builds are per-machine, so much of the additional scripting to handle different targets during the flashing process can be omitted.
* Stock L4T provides its initrd in prebuilt form, which requires disassembling and reassembling the initrd in the flashing scripts.  With OE, we can build the flashing initrd directly.
* Stock L4T requires customizing the external drive's flash layout to specify the exact size of the storage device, in sectors.  That's not required with the approach used here.
* Stock L4T inserts udev rules on the host during flashing and does some network setup to talk to the device.  This process does not use any networking and does not require any udev rules changes during the flashing process.  You also don't have to be root to execute this process, if you have followed the instructions [here](https://github.com/OE4T/meta-tegra/wiki/Flashing-the-Jetson-Dev-Kit#avoiding-sudo), although `bmaptool copy` does need root access for its setup, and the script will run it under `sudo` for you.