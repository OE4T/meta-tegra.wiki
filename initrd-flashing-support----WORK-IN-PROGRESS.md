Notes on extending support for flashing Jetson devices that boot from external storage media (NVMe, USB).

Branch with work in progress is at [wip-initrd-flashing](https://github.com/OE4T/meta-tegra/tree/wip-initrd-flashing). This is based off the master branch and JetPack 5.

Last update: 12 Dec 2022

* The branch currently supports t194 (Xavier) platforms only.  Tested with Xavier NX (eMMC) and NVMe so far.
* For building, the `libusbgx` recipe must be available (from the meta-oe layer).
* You should disable auto-mounting of filesystems on USB mass-storage devices on your host. On Ubuntu 22.04, you can do this in Settings, under "Removable Media", checking the "Never prompt or start programs on media insertion" box.
* Having the `bmap-tools` package installed on your host speeds up writing the partitions.
* Having a serial console connection to your Jetson is strongly recommended.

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
1. Flashes the boot partitions (in the SPI flash) with the bootloaders.
2. Uses the RCM boot feature to download a special [initrd and kernel](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/images/tegra-initrd-flash-initramfs.bb) that sets up the device as a USB mass storage gadget.
3. Waits for the USB storage device to appear on the host, then uses the [make-sdcard](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-bsp/tegra-binaries/tegra-helper-scripts/make-sdcard.sh) script to format and write the partitions.

Currently, the device does not automatically reboot after writing is complete.  You should disconnect the storage device from your host with the command `udisksctl power-off -b /dev/sdX` (where `X` is the appropriate letter for where the device was attached), then power cycle the device (or use `reboot -f` on the serial console).

Assuming the Jetson reboots successfully, you can verify that it used the external storage in a couple of ways:
* From the UEFI bootloader, hit ESC to get to the menu, select 'Boot Manager' and check that the first item in the list is your external drive.
* From Linux, use `df /` to see that the root filesystem was mounted from a partition on your external device.

# Yet to do
* Automate the reboot process post-flashing.  When the host disconnects, the device should be able to detect that the UDC has been suspended via sysfs and then reboot automatically.
* Clean up the initrd scripts used for running the USB gadget, and maybe provide some easy customization hooks.
* Test on other platforms, particularly Orin, and with USB storage.
* Look into renaming/refactoring the host-side scripts (e.g., `make-sdcard.sh`), and possibly switching from dynamically generating the `doflash-initrd.sh` to something a bit more static.
* Verify the process works with a secured device, even with pre-signed binaries.
* Look at back-porting to the R32.7 branches

# Possible future enhancements
* Develop the kernel/initrd used here into a more general "recovery" image, and/or applied for cross-version OTA updates, although the specific use cases will probably require something a bit different and need more customization.
* See if something could be done to automate setup when using LUKS encryption.  Direct formatting and partition writing from the host isn't really an option there.  A hybrid approach (formatting and cryptsetup done on the device, then exporting the encrypted partitions via USB) might be workable, assuming the partition count stays small and we can enhance the USB gadget setup to make it easier to identify which partition is which.

# How it works

* The tegra194 helper script now supports a `--external-device` option that passes appropriate options to `tegraflash.py` (needed since one of the BCTs appears to include information the external storage device for the boot chain to work), and an `--rcm-boot` option to allow direct download/execution of a kernel+initrd image.
* The SDcard-related support in the `nvflashxmlparse` and `make-sdcard` scripts was generalized to just distinguish between the 'boot' device and the 'rootfs' device.  The `make-sdcard` script also gets a new `--serial-number` option for locating the device to write to by the serial number attribute advertised by the USB gadget.
* The [tegra-flash-init](https://github.com/OE4T/meta-tegra/blob/wip-initrd-flashing/recipes-core/initrdscripts/tegra-flash-init_1.0.bb) recipe was added to install a minimal init script for the flashing kernel, which sets up a USB mass storage gadget for the device to be flashed (passed to it via the kernel command line).  The serial number advertised by the gadget is the one populated in the device tree by the bootloaders (and matches the one in the CVM EEPROM).
* The `doflash-initrd.sh` script and the flashing kernel/initrd are added to the tegraflash package.  The script calls on the tegra194-flash-helper script three times (boot flashing, RCM booting, then partition writing).  The serial number (from the Jetson's CVM EEPROM) is extracted during RCM booting and used to locate the correct `/dev/sdX` device for the partition writing.
