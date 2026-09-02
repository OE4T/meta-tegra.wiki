# Video

See https://youtu.be/ylit5CGTGgc

# Notes

## r39.2.1 Jetpack 7.2.1 release 
 * See https://github.com/OE4T/meta-tegra/pull/2323
 * Point release with bug fixes.
 * L4T added support for T3000 Thor variant
## Tegrademo extended
 * See https://github.com/OE4T/tegra-demo-distro/pull/401
## r36.5.2
 * See https://github.com/OE4T/meta-tegra/pull/2322/changes
## Linux Yocto 6.18 kernel support
 * Should be working, open an issue for any problems noticed.
## AI Policy
 * See https://github.com/OE4T/meta-tegra/pull/2320
## Fusing questions
 * See discord question at https://discord.com/channels/1495072784135618590/1495072784789803235/1535311905093058671
```
in your experience what is the impact to not use the efivars in linux, or at least not using authentificated efivars, I aim to use only PKC for signing and enable secureboot and not using (SBK, OemK1/K2, EKB)?
```
 * Is there a way to update the bootloader with out using UEFI variables?
 * FSKP (Factory secure key provisioning) may be a solution for use case describes.
 * Suggest sticking to what NVIDIA supports if possible related to use of secure boot.

