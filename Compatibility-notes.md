# OLDEST_KERNEL
The kernel provided by NVIDIA for the Jetson TK1 is currently based on Linux 3.10, so you must set the OLDEST_KERNEL variable so the glibc will work properly.  The jetson-tk1 machine configuration file does this, but if you build for other armv7 machines, you'll need to set this in a distro configuration file so it's consistent across all machines with that architecture.

This was also true for the Jetson TX1 kernel in L4T releases prior to R28.1.

# GCC 5 required for CUDA
The CUDA toolkit does not support GCC 6 or later.  For morty and pyro builds, you'll need to set GCCVERSION to "5.%" in your builds if you need to build CUDA applications.  Since GCC 5 was removed from OE-Core master after the pyro release, recipes for CUDA packages cannot be built without bringing in another layer to provide the GCC 5 recipes.