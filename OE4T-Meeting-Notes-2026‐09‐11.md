
## Video
https://youtu.be/FeBsj_lBnjY

## Attendees
10

## Updates since last time
 * 36.5.2 update is now in scarthgap
 * Jetpack 7.2.1 went to wrynose
 * Both minor updates
 * Linux Yocto 6.18 kernel

## AI Use in contribution guide
 * AI policy is now in with contributing guidelines, see https://github.com/OE4T/meta-tegra/blob/master/CONTRIBUTING.md#ai-usage-policy



## Topic/talk about meta-tegra for Yocto Project Developer Day Tuesday Oct 6th
 * Shared link to slides from previous summits

## Yocto developer summit virtual in December.
 * CFP is not out yet
 * 1st through 3rd of December.
 * Can do 30 minute slots.
 * Will likely have 300+ participants

## Xavier support for r36
 * Haven’t tried anything with r39 yet.  Might no longer be supported, especially in UEFI.
 * Latest status is at https://github.com/OE4T/oe4t-extended-bsp/pull/1 
 * Latest meeting discussion at https://github.com/OE4T/meta-tegra/wiki/OE4T-Meeting-Notes-2025%E2%80%9011%E2%80%9014 

## Tensorrt and libnvinfer-lean
 * Original post at https://discord.com/channels/1495072784135618590/1495072784789803235/1540028861893312622 
 * Had to put tensorrt-core in the depends and remove from the RDEPENDS, add tensorrt-core-lean in the RDEPENDS 
 * Tensorrt-lean strips out content for building the model files.  Drops image from ~1.8G to 1G.
 * Tensorrt-core libraries are now broken out by architecture.
 * Opened discussion at https://github.com/orgs/OE4T/discussions/2349  

## Connections to Nist National Vulnerability Database (NVD)[https://nvd.nist.gov/]
 * Report for CVE reporting will be included in an upcoming PR.

## Working on internal pipelines at NVIDIA, proactive work against upstream
 * master meta-tegra from master of openembedded
 * master meta-tegra from master-next of openembedded
 * Working on Linux 7.2
