Starting with the `warrior` branch, meta-tegra includes a `contrib` layer with user-contributed recipes
for optional inclusion in your builds.  The layer includes recipes for gcc7 that you can use for compatibility
with CUDA 10.0.

## Configuring your builds for gcc 7
1. Use ```bitbake-layers add-layer``` to add the `meta-tegra/contrib` layer to your project in ```build/conf/bblayers.conf```.
2. Reference the GCC version in your ```build/conf/local.conf``` like this:
```
GCCVERSION = "7.%"
```
3. Add these lines to your ```build/conf/local.conf``` to prevent errors like "cannot compute suffix of object files" due to missing fmacro-prefix-map support on GCC7 and based on the [default setting on the warrior branch](https://git.yoctoproject.org/cgit/cgit.cgi/poky/tree/meta/conf/bitbake.conf?h=warrior#n613):
```
# GCC 7 doesn't support fmacro-prefix-map, results in "error: cannot compute suffix of object files: cannot compile"
DEBUG_PREFIX_MAP_remove = "-fmacro-prefix-map=${WORKDIR}=/usr/src/debug/${PN}/${EXTENDPE}${PV}-${PR}"
```
