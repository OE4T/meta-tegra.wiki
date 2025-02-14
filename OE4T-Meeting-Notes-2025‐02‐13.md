# Attendees
6

# Video
https://youtu.be/YI_WwiMb38A

# Discussion
* Jetpack 4 Mender + Uboot + TX2 Issue
  * See element thread [here](https://matrix.to/#/!mKaltPMAHUgQwPUKcH:gitter.im/$xvPfnhEYNz4OWlgpOsM4v_3ySpLkJ6xRFocjj0G_7eI?via=gitter.im&via=matrix.org&via=3dvisionlabs.com)
  * Will post follow up on this in meta-mender-community layer.
* WIP branch for r36.4.3 and "super" mode.
  * See post [here](https://matrix.to/#/!mKaltPMAHUgQwPUKcH:gitter.im/$N2H5oQkSv_V8V-y3sY-yp3-XjGcfkonW8EE2fEx2TPI?via=gitter.im&via=matrix.org&via=3dvisionlabs.com) on element.
  * See branch [here](https://github.com/OE4T/meta-tegra/pull/1837) and link to test sheet.
  * Not sure about what to tell people about upgrading to 36.4.3
    * Look at devicetree changes
    * Won’t automatically switch to super mode on upgrade, also need nvpmodel switch.
* Current state of branches/Yocto Kernel
  * Last week had reports about Scarthgap 6.6 kernel missing nvbootctrl.
  * Backported 6.12 patches to 6.6 in Scarthgap.
  * 6.6 in master was dropped yesterday (since it’s gone upstream)
  * Only branch left with 6.6 on it is styhead.  Will pull add pull request from Scarthgap there.
  * Styhead still has 6.10
  * Scarthgap will eventually get 6.12, likely in April.  Probably won’t be default.
    * Want to wait to hear from NVIDIA about official support for 6.12 before bringing this into scarthgap.
* Automated testing
  * Tim has automation setup using [Labgrid](https://labgrid.readthedocs.io/en/latest/) - has decided to use this vs LAVA based on experience with the two.
  * Planning to write some instructions about using Labgrid.
  * Discussed potential to use swupdate demo with this for Tegra.
  * Discussed open KVM hardware at https://github.com/TechxArtisanStudio/Openterface_Mini-KVM_Hardware
  * Discussed solution for putting devices in recovery in automated fashion for use with testing flash scripts.
