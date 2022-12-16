Notes on extending support for flashing Jetson devices that boot from external storage media (NVMe, USB).

Branch with work in progress is at [wip-initrd-flashing](https://github.com/OE4T/meta-tegra/tree/wip-initrd-flashing). This is based off the master branch and JetPack 5.

Last update: 16 Dec 2022

* The branch currently supports t194 (Xavier) and t234 (Orin).
* For building, the `libusbgx` recipe must be available (from the meta-oe layer).
* You should disable auto-mounting of filesystems on USB mass-storage devices on your host. On Ubuntu 22.04, you can do this in Settings, under "Removable Media", checking the "Never prompt or start programs on media insertion" box.
* Having the `bmap-tools` package installed on your host speeds up writing the partitions (but requires `sudo`).
* Having a serial console connection to your Jetson is strongly recommended.
* For t234 flashing, you must have the `abootimg` command available (install the `abootimg` package on Ubuntu 22.04).

Tested so far:
* jetson-xavier-nx-devkit-emmc with NVMe
* jetson-agx-orin-devkit with NVMe
* jetson-agx-orin-devkit with USB stick
* jetson-agx-xavier-devkit with USB stick
* Some of the above, flashing to the internal eMMC using the initrd-based flasher

For updates/discussion/comments, please use [this room in the OE4T Gitter](https://gitter.im/OE4T/initrd-flashing).

# Build configuration

Add these lines to your `local.conf`:
```
TNSPEC_BOOTDEV:jetson-xavier-nx-devkit-emmc = "nvme0n1p1"
TEGRA_BOOTORDER_OVERLAY:jetson-xavier-nx-devkit-emmc = "BootOrderNvme.dtbo"
```

* If trying this out with a different Jetson device, use the MACHINE name for the override in the above.
* If trying USB storage instead of NVMe, use `sda1` as the boot device and use the `BootOrderUsb.dtbo` overlay.

# Flashing after build

1. Put the Jetson device into recovery mode and connect it to your host via the USB OTG port.
2. Unpack the `tegraflash` tarball into an empty directory.
3. `cd` to that directory and run `./doflash-initrd` (using `sudo` if necessary) to start the flashing process.

The script:
1. Uses the RCM boot feature to download a special [initrd and kernel](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/images/tegra-initrd-flash-initramfs.bb) that sets up the device as a USB mass storage gadget.
2. Waits for the USB storage device to appear on the host, then uses the [make-sdcard](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-bsp/tegra-binaries/tegra-helper-scripts/make-sdcard.sh) script to format and write the partitions.
3. The `make-sdcard` script uses the `udisksctl power-off` command to disconnect the USB device after writing.  The initrd flashing script running on the device monitors the connection status, and when the host disconnects, it reboots automatically.
4. Waits for the Jetson to reappear on the USB bus, then flashes the boot partitions (in the SPI flash, or the eMMC for AGX Xavier) with the bootloaders.

If you set `SKIP_BL_FLASH=1` (environment variable) when invoking the `doflash-initrd.sh` script, step 4 is skipped and the reboot at the end of step 3 is a normal reboot into the OS.  You can use this to flash just a new rootfs/kernel if nothing in the boot chain has changed.

The order of the steps list above was chosen because on t234/Orin platforms, the SPI flash programming applet doesn't appear to support rebooting back into recovery mode.

Assuming the Jetson reboots successfully, you can verify that it used the external storage in a couple of ways:
* From the UEFI bootloader, hit ESC to get to the menu, select 'Boot Manager' and check that the first item in the list is your external drive.
* From Linux, use `df /` to see that the root filesystem was mounted from a partition on your external device.

# Yet to do
* More cleanup of the initrd scripts used for running the USB gadget, and maybe provide some easy customization hooks.
* Allow for a separate flash layout for the external device, rather than just splitting the default layout, to make it easier to switch back and forth for development purposes.
* Look into renaming/refactoring the host-side scripts (e.g., `make-sdcard.sh`), and possibly switching from dynamically generating the `doflash-initrd.sh` to something a bit more static.
* Verify the process works with a secured device, even with pre-signed binaries.
* Come up with a better way to exclude the boot order DTB overlay when RCM-booting (on t234) than the current hack in the helper script.
* Revisit the use of normal USB flashing for programming the bootloaders.
* Eliminate the layer dependency on meta-oe, either by pulling a copy of the `libusbgx` recipe into the layer, or using a script to manipulate the gadget configuration.
* Eliminate the dependency on having `abootimg` installed to manipulate the initrd image, or at least make it optional... We could build in the necessary kernel command line arguments for initial flashing by default, perhaps.
* Look at back-porting to the R32.7 branches

# Possible future enhancements
* Develop the kernel/initrd used here into a more general "recovery" image, and/or applied for cross-version OTA updates, although the specific use cases will probably require something a bit different and need more customization.
* See if something could be done to automate setup when using LUKS encryption.  Direct formatting and partition writing from the host isn't really an option there.  A hybrid approach (formatting and cryptsetup done on the device, then exporting the encrypted partitions via USB) might be workable, assuming the partition count stays small and we can enhance the USB gadget setup to make it easier to identify which partition is which.

# How it works

* The helper scripts now support an `--external-device` option that passes appropriate options to `tegraflash.py` (needed since one of the BCTs appears to include information the external storage device for the boot chain to work), and an `--rcm-boot` option to allow direct download/execution of a kernel+initrd image.
* The SDcard-related support in the `nvflashxmlparse` and `make-sdcard` scripts was generalized to distinguish between the 'boot' device and any 'rootfs' device.  The `make-sdcard` script also gets a new `--serial-number` option for locating the device to write to by the serial number attribute advertised by the USB gadget.
* The [tegra-flash-init](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/initrdscripts/tegra-flash-init_1.0.bb) recipe was added to install a minimal init script for the flashing kernel, which sets up a USB mass storage gadget for the device to be flashed (passed to it via the kernel command line).  The serial number advertised by the gadget is the one populated in the device tree by the bootloaders (and matches the one in the CVM EEPROM).
* The `doflash-initrd.sh` script and the flashing kernel/initrd are added to the tegraflash package.  The script calls on the flash-helper script three times (boot flashing, RCM booting, then partition writing on t194; RCM, partition writing, then boot flashing on t234).  The serial number (from the Jetson's CVM EEPROM) is extracted during RCM booting and used to locate the correct `/dev/sdX` device for the partition writing.
* A `find-jetson-usb` script has been added to wait for the appearance of the Jetson (in recovery mode) on the host USB bus.

# Notes
* RCM booting on T194 platforms bypasses the UEFI bootloader, directly loading the kernel from nvtboot.  This means that the kernel/initrd does not have access to any EFI variables.  UEFI *is* used in the RCM boot chain on T234 platforms.

# Comparison with stock L4T initrd flashing
* OE builds are per-machine, so much of the additional scripting to handle different targets during the flashing process can be omitted.
* Stock L4T provides its initrd in prebuilt form, which requires disassembling and reassembling the initrd in the flashing scripts.  With OE, we can build the flashing initrd directly.
* Stock L4T performs bootloader flashing from the initrd.  For now, we flash the bootloader using the normal USB flashing process, but could move this into the initrd with some additional work.
* Stock L4T requires a separate flash layout file for the external drive.  This is not yet supported in OE (the default layout is split automatically), but is on the to-do list as an option.
* Stock L4T requires customizing the external drive's flash layout to specify the exact size of the storage device, in sectors.  That's not required with the approach used here.
* Stock L4T supports prebuilding/signing for use with their massflash scripts.  We don't support NVIDIA's massflash, but prebuilding/signing should be possible.