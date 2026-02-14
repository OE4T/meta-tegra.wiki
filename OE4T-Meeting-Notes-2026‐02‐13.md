# Attendees

10

# Video

https://youtu.be/BlmwmdWXuSc 

# Discussion

## Virtualization and containers
 * Upstream changes for virtualization, recent talk from Bruce at https://pretalx.com/openembedded-workshop-2026-2025/talk/ZGLVF7/
## Docs
 * Move release notes into markdown for any currently supported branches, archive old branches.
 * Replace deleted wiki pages
 * Add not reviewed marker for pages backported.
 * Add docs to meta-tegra-docs repo
 * Cliff to add a commit to run prettier to format markdown, CI action to match format before merge.
## OTA improvements
  * See working branch at https://github.com/madisongh/tegra-demo-distro/tree/wip-ota-ab-improvements
  * Based on 36.4 UEFI, removes ESP partition for L4TLauncher.
  * Only update QSPI flash when changed.
  * Need to test upgrade paths and detail the steps to upgrade from an ESP partition setup to this setup.
## 38.4.0 work in progress upgrade
 * See https://matrix.to/#/#oe4t-jetpack-7-thor:gitter.im
 * See project backlog at https://github.com/orgs/OE4T/projects/4 
 * Will merge on top of master.
 * Will keep the wip branch but stop updates and will create 38.4 branch on master.
 * Missing video codec
 * Working to get sources accessible and shared publicly
 * Security changes in progress.
 * Working with OTA team on improvements.
## 36.5.0 work in progress upgrade
 * See https://github.com/OE4T/meta-tegra/pull/2141
 * Will go into master with out of tree kernels available on linux 6.18 kernel.
 * Crypto and audio drivers need work.
 * Keeping 6.12 kernel recipe in the layer so we can keep this until 6.18 is stable.
 * Once in master will backport to Scarthgap.
## 35.6.4 work in progress upgrade
 * See https://github.com/OE4T/meta-tegra/pull/2139
## NVIDIA Open Req
 * See https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/Senior-Embedded-Software-Engineer---Yocto-and-Linux-for-Tegra_JR2012426 
