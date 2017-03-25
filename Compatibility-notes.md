# OLDEST_KERNEL
The kernel provided by NVIDIA for the Jetson TK1 and TX1 is currently based on Linux 3.10, so you must set the OLDEST_KERNEL variable so the glibc will work properly.  The jetson-tx1 and jetson-tk1 machine configuration files do this, but if you build for other aarch64 or armv7 machines, you'll need to set this in a distro configuration file so it's consistent across all machines with that architecture.

# GCC 5 required for CUDA
The CUDA toolkit does not support GCC 6 or later.  For morty builds, you'll need to set GCCVERSION to "5.%" in your builds if you need to build CUDA applications.