# OLDEST_KERNEL
The kernel provided by NVIDIA for the Jetson TK1 is currently based on Linux 3.10, so you must set the OLDEST_KERNEL variable so that glibc will work properly.  The jetson-tk1 machine configuration file does this, but if you build for other cortexa15 machines, you'll need to set this in a distro configuration file so it's consistent across all machines with that architecture.

This was also true for the Jetson TX1 kernel in L4T releases prior to R28.1.

# GCC 5 required for CUDA 7 and CUDA 8
The CUDA toolkit does not support GCC 6 until version 9.0.  For morty and later builds, you'll need to set GCCVERSION to "5.%" in your builds if you need to build CUDA applications.  Since GCC 5 was removed from OE-Core in the rocko release, recipes for CUDA 7 and CUDA 8 packages cannot be built without bringing in another layer to provide the GCC 5 recipes, or forward-porting the GCC 5 recipes to your distro layer (if you have one).

CUDA 6.5 (for the TK1) officially requires GCC 4, but GCC 5 may be made to work.

# GCC 6 required for CUDA 9
The CUDA toolkit does not support GCC 7 in version 9.0.  For rocko-l4t-r28.2 and later builds, you'll need to set GCCVERSION to "6.%" in your builds if you need to build CUDA applications.  Since GCC 6 was removed from OE-Core master after the rocko release, recipes for CUDA packages cannot be built without bringing in another layer to provide the GCC 6 recipes, or forward-porting the GCC 6 recipes to your distro layer (if you have one).
