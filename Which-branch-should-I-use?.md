# Currently maintained branches #

Last update: 08 Jan 2020

Branches are named for the OE-Core branch name they track.
* **master** - never stable, L4T R32.3.1/JetPack 4.3 for TX1/TX2/Xavier/Nano
* **zeus-l4t-r32.3.1** - L4T R32.3.1/JetPack 4.3 for TX1/TX2/Xavier/Nano
* **zeus** - L4T R32.2.3 for TX1/TX2/Xavier/Nano
* **warrior** - L4T R32.1 for TX1/TX2/Xavier/Nano, L4T R21.7 for TK1
* **warrior-l4t-r32.2** - L4T R32.2 for TX1/TX2/Xavier/Nano, L4T R21.7 for TK1
* **thud** - L4T R28.2.1 for TX1 and TX2, L4T R21.7 for TK1
* **thud-l4t-r28.3** - L4T R28.3 for TX1/TX2, L4T R21.7 for TK1
* **thud-l4t-r32.1** - L4T R32.1 for TX1/TX2, L4T R21.7 for TK1 (not fully tested)

Older branches, no longer active
* **sumo** - L4T R28.2.1 for TX1 and TX2, L4T R21.7 for TK1
* **rocko** - L4T R28.1 for TX1 and TX2, L4T R21.6 for TK1
    * **rocko-l4t-r28.2** - updates TX1 and TX2 to L4T R28.2.1, TK1 to L4T R21.7
* **pyro** - L4T R24.2.1 for TX1, R27.1 for TX2
    * **pyro-l4t-r24.2.2** - updates TX1 to L4T R24.2.2
    * **pyro-l4t-r28.1** - updates TX1 and TX2 to L4T R28.1
* **morty** - L4T R24.2.1 for TX1, R21.5 for TK1, no TX2 support
* **krogoth** - L4T R24.1 for TX1
* **jethro** - used for initial development, very out of date

Work-in-progress branches: these are temporary, and should *not* be used for production work
* **wip-zeus-l4t-r32.3.1** - L4T R32.3.1 for TX1/TX2/Xavier/Nano
* **wip-l4t-r32.2** - L4T R32.2 for TX1/TX2/Xavier/Nano, L4T R21.7 for TK1, now obsolete
* **wip-thud-l4t-r31.0.1** - original branch for Xavier bringup, now obsolete
* **wip-thud-l4t-r31.1.0** - L4T R31.1.0/JetPack 4.1.1 Developer Preview content for Xavier, now obsolete
* **wip-l4t-r32.1.0** - L4T R32.1.0/JetPack 4.2 update, now obsolete

## Testing ##
For each major OE-core branch update and for each L4T BSP update, the following tests are typically performed:
1. Verify that `core-image-sato` builds for all platforms, and `core-image-weston` builds for all platforms where Weston is supported.
2. Build OpenCV with CUDA supported enabled (not for TK1).
3. Flash and boot sato and weston images on development kit hardware, using HDMI for video output and a USB keyboard and mouse.
4. For development kits that have built-in cameras, verify image capture works using a gstreamer pipeline.
5. Play a sample H.264 video with sound (output through HDMI).
6. Run the `deviceQuery` and `UnifiedMemoryStreams` CUDA sample programs (not for TK1).
7. Run one or more of the Vulkan sample program on the sato image to verify Vulkan support is working (not for TK1).