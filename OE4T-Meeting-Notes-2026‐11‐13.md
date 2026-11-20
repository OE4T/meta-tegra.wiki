## Attendees
16

## Video
https://youtu.be/5YPh2uhei1Q

## Agenda
* Jetpack 5 new/final release.
  * Jetpack 5 is EO now, see https://forums.developer.nvidia.com/t/announcing-end-of-life-for-nvidia-jetpack-5-with-the-release-of-jetpack-5-1-8/387447 
  * Sort of already EOL’d the Jetpack 5 branch, scarthgap r35.x branch is there, already pushed to no longer supported list.
  * Looking for volunteers to update who are actively using today.
 * Ridgerun Jetpack 5 support
  * CIP kernel support for kernel 5.10.  See https://cip-project.org/about/linux-kernel-core-packages
  * Have recipes for this but aren’t shared publicly.
  * Ridgerun supports making this kernel work on customer hardware.
  * Can support both jetpack and Yocto, most support is on the kernel side.
  * Don’t have a way to support closed source binaries..
* S3boto support
  * See https://lists.openembedded.org/g/bitbake-devel/message/20394 
  * Terraform deployment at https://registry.terraform.io/modules/cattle-ops/gitlab-runner/aws/latest 
* Tegra yocto kernel cache
  * See https://github.com/OE4T/tegra-kernel-cache 
  * Trying to keep up to date, best effort.
  * Typically keep in packet or push to kernel cache but not update meta-tegra until it updates in master.
  * https://moto-timo.github.io/kcve/ 
  * https://bodnuti.dev/ 
* Linux Yocto
  * Currently plan is to keep up with kernel 7.  
  * Don’t have a way to keep up with minor releases when there’s an LTS available.  
  * Not sure about the plan for the yocto LTS kernel.  Hoping 6.18 will last until then.
  * Do have linux-yocto in Jetpack 5 but don’t have the kernel cache.
* Jetpack 6 upgrade to xavier 
  * See code https://github.com/OE4T/oe4t-extended-bsp
  * Compute stack was not part of the public release.  Stuck with the versions that existed around the time of the release that supported xavier
  * Almost everything worked, compute wise but tensorrt didn’t work.
  * Jetpack 6 released UEFI initially, eventually was removed.
* Kernel encryption
  * See https://discord.com/channels/1495072784135618590/1495072784789803235/1569988192613048390
  * Not currently supported, if there’s a reason someone has to support it, will accept contributions for this.


