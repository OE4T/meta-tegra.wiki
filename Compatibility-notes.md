# OLDEST_KERNEL
The kernel provided by NVIDIA is based on Linux 3.10, so you must set the OLDEST_KERNEL variable so the glibc will work properly.  The jetson-tx1 machine configuration file does this, but if you build multiple aarch64 machines, you'll need to set this in a distro configuration file so it's consistent across all machines with that architecture.

# GCC 5 required for CUDA
The CUDA toolkit does not support GCC 6 or later.  For morty builds, you'll need to set GCCVERSION to "5.%" in your builds if you need to build CUDA applications.