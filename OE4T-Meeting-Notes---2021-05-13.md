# Video:
See [this link](https://youtu.be/8Rc46O9Fyu4)

# Attendees: 
11

# Topics:
## New Community Repository
See new meta-tegra-community repository at https://github.com/OE4T/meta-tegra-community
* Meant for packages which:
    * Have additional dependencies beyond the layers required for https://github.com/OE4T/meta-tegra/
    * Need additional ability/knowledge/resrouces to maintain, may not meet the same requirements for maintenance or support across platforms and releases as https://github.com/OE4T/meta-tegra/
* Preferred using a new repository rather than dynamic layers because:
    * Recipes are more difficult to find due to the extra layer of indirection.
    * Dependencies on multiple layers are more difficult to express.

## OTA Reflash Process Overview

* Matt shared a walk through of https://github.com/OE4T/meta-tegra/wiki/Over-the-air-reflashing-process
* Initial implementation covers an upgrade from warrior R32.1 to dunfell R32.5
* Initially bench tested on TX2 Cboot, Nano eMMC, Xavier NX and AGX Xavier eMMC.

## Jetson Roadmap Update

See https://forums.developer.nvidia.com/t/jetson-software-roadmap-for-2h-2021-and-2022/177721 and https://developer.nvidia.com/embedded/develop/roadmap 
* Jetpack 4.6 will be the last release for Nano, Nano 2GB, Jetson TX1, and Jetson TX2.
* Jetpack 5.0 preview release Q1-2022 and production 2H-2022
    * CBoot to be replaced by UEFI
    * Trusty to be replaced by OP-TEE 

## Release Engineering/Integration Issues Discussion

* See updates on this page at https://github.com/OE4T/meta-tegra/wiki/L4T-Integration-Issues 
* NVIDIA is requesting additional information about libglvnd and libdrm and motivation behind replacing with open source components.

Meeting Time:
The next meeting will be June 10th at 9AM MDT: https://teamup.com/event/show/id/46LNB1AeCn35BtzspAq6m8Bwmzhy18 