# Currently maintained branches #

Branches are named for the OE-Core branch name they track.
* **master** - never stable, L4T R28.2.1 for TX1 and TX2, L4T R21.7 for TK1
* **thud** - L4T R28.2.1 for TX1 and TX2, L4T R21.7 for TK1
* **sumo** - L4T R28.2.1 for TX1 and TX2, L4T R21.7 for TK1
* **rocko** - L4T R28.1 for TX1 and TX2, L4T R21.6 for TK1
    * **rocko-l4t-r28.2** - updates TX1 and TX2 to L4T R28.2.1, TK1 to L4T R21.7

Older branches, no longer active
* **pyro** - L4T R24.2.1 for TX1, R27.1 for TX2
    * **pyro-l4t-r24.2.2** - updates TX1 to L4T R24.2.2
    * **pyro-l4t-r28.1** - updates TX1 and TX2 to L4T R28.1
* **morty** - L4T R24.2.1 for TX1, R21.5 for TK1, no TX2 support
* **krogoth** - L4T R24.1 for TX1
* **jethro** - used for initial development, very out of date

Work-in-progress branches: these are temporary, and should *not* be used for production work
* **wip-thud-l4t-r31.0.1** - original branch for Xavier bringup, now obsolete
* **wip-thud-l4t-r31.1.0** - L4T R31.1.0/JetPack 4.1.1 Developer Preview content for Xavier (TX2 also works).

## Testing ##
Basic build and boot tests with `core-image-minimal` and `core-image-sato` images are done with each branch update and L4T update. For TX1 and TX2 with L4T R28.2 and later, `core-image-weston` images are also tested. There is no formal test plan; volunteers are welcome to help with putting together better tests (and execute them)!