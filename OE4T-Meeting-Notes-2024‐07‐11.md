# Video

Unfortunately did not get a recording of this meeting

# Attendees
6

# Topics
* Qt issues/crash with Jetpack 6
  * See thread at https://github.com/OE4T/meta-tegra/issues/1613
  * Missing tests for non weston backends
    * Can add modetest or kmscube to the test spreadsheet.
* General branch updates
  * Have been changes for Jetpack 6 updates last month.
  * R32.7 branch kirkstone now uses 32.7.5.  Very minor update, added support for a new SKU for TX2-NX.
  * Overlay on top of 32.7.5 coming soon which will provide DRAM controller firmware updates for new PCNs.
* Manufacturing/fuses and security
  * Chad posed a question about mass fusing limitations with key in [this thread](https://matrix.to/#/!qJMWWUfzttaurEBEqL:gitter.im/$ftq9ECQwW7OTfLbzIK_UwtlArqfQfa4dWdR8Il7vqdM?via=gitter.im&via=matrix.org&via=3dvisionlabs.com)
* Patches coming for [digsigserver](https://github.com/madisongh/digsigserver)
  * Cleanup issues where files weren’t getting cleaned up and would eventually run out of memory.
  * Also working on a rockchip platform, have some additional patches coming to support rockchip.
