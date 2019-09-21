The `meta-tegra` layer includes MACHINE definitions for NVIDIA's Jetson development kits. If you are developing a custom device using one of the Jetson modules with, for example, a custom carrier board, or you just want to modify the default boot-time configuration (pinmux, etc.) for an existing development kit as a separate MACHINE in your own metadata layer, you may need to supply a MACHINE-specific file for your builds.

**IMPORTANT:** For any custom carrier board/hardware design, make sure you consult the appropriate Platform Adaptation and Bring-Up Guide document available from the [NVIDIA Developer Download site](https://developer.nvidia.com/embedded/downloads) to get all the details on how to customize the pinmux configuration and other low-level hardware configuration settings. _Failing to provide the correct settings could damage your device._

Boot-time hardware configuration and boot flash programming is particularly complicated for Jetson modules, and varies substantially between models. Consult a recent version of the [L4T Driver Package Documentation](https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-322/index.html), particularly the "BSP Customization" and "Bootloader" chapters, for background information.  As mentioned above, the Platform Adaptation documentation is also a good reference.

# Jetson-TX1 #
No additional build-time files are necessary for MACHINEs based on the Jetson-TX1 module. All customizations can be done in the device tree and/or U-Boot.  You'll need to point your build at your customized kernel and/or U-Boot repository and set variables in the machine `.conf` file for your custom device.

# Jetson-Nano #
The only MACHINE-specific build-time file for Jetson-Nano is the SDCard layout file used by `recipes-bsp/sdcard-layout/sdcard-layout_1.0.bb`.  If you modify the partition layout for the SDCard, you'll need to supply a copy of the `sdcard-layout.in` file that matches the SDCard partitions you define in your customized version of the `flash_l4t_t210_spi_sd_p3448.xml` file from the L4T BSP.

# Jetson-TX2 and Jetson-TX2i #
For the Jetson-TX2 family, there are several boot-time configuration files that are machine-specific. Be sure to follow the Platform Adaptation Guide documentation carefully so all of the necessary customizations for the BPMP device tree and the MB1 `.cfg` files for the pinmux, PMIC, PMC, boot ROM, and other on-module hardware get created properly.

The recipe `recipes-bsp/tegra-binaries/tegra-flashvars_32.2.1.bb` (for L4T R32.2.1) installs a file called `flashvars` that identifies the boot-time configuration files that need to be processed by the `tegra186-flash-helper` script for feeding into NVIDIA's flashing tools.  You'll need to supply a customized copy of the `flashvars` file in your BSP layer, and the files listed in that file must be installed into `${datadir}/tegraflash` in the build sysroot by another recipe. The `recipes-bsp/tegra-binaries/tegra-bootfiles` recipe in `meta-tegra` extracts the files for the Jetson development kits from the L4T BSP package, so look there for more information.

# Jetson AGX Xavier #
Jetson AGX Xavier systems are similar to Jetson-TX2, but have only two customizable boot-time files - the BPMP device tree and the PMIC configuration.  Consult the NVIDIA documentation for the customization steps, and see the Jetson-TX2 section above on this page for how to integrate your custom files into the build.

# Custom MACHINE definitions for existing hardware #
If you need to define an alternate MACHINE configuration for an NVIDIA Jetson development kit without altering the boot-time configuration files for hardware initialization, you can have your MACHINE reuse the existing files in `meta-tegra`. For example, let's say you want to create `tegraflash` packages for the Jetson-TX2 development kit for both the default cboot->U-boot->Linux boot sequence as well as for booting directly from cboot to Linux, without U-Boot.  In your BSP or distro layer, you could add a machine configuration file called, for example, `conf/machine/jetson-tx2-cboot.conf` that looks like this:
```
MACHINEOVERRIDES = "jetson-tx2:${MACHINE}"
require conf/machine/jetson-tx2.conf
PACKAGE_EXTRA_ARCHS_append = " jetson-tx2"
PREFERRED_PROVIDER_virtual/bootloader = "cboot-prebuilt"
```
This would override the bootloader settings in the default `jetson-tx2` configuration to use cboot instead of U-Boot, but otherwise reuse all of the MACHINE-specific packages, files, and settings for the `jetson-tx2` MACHINE in `meta-tegra`.