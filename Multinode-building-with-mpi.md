# Building Intel® Distribution of Caffe* with MPI support #
This is a part of [Multi-node guide](Multinode-guide). It is recommended to start from there.


## Introduction
Intel® Distribution of Caffe* was built and tested on CentOS 7.

You need to download and install MPI implementation, you have many different implementations to choose from:
* Intel MPI
* MPICH
* Open MPI
* and others

When using Intel MPI, there is no Linux package available and it does not set environment variables. By default it is installed in `/opt/intel` directory, which contains scripts like: mpivars.sh, mklvars.sh, etc. in subdirectories.

MPICH is distributed by packages system, however by default, it is not loaded in the system. You need to load it with module command (environment-modules package), i.e. like this: `module load mpi/mpich-x86_64`.

### Compilation flags
Intel® Distribution of Caffe* multi-node introduces a new compilation flag `USE_MPI`. When using Make or CMake you need to make sure that this flag is enabled (`USE_MPI=1`). How to enable it in both build systems will be explained later. `CPU_ONLY` flag works the same as in single-node.

### Shared network storage
If a shared filesystem such as Lustre (LFS) is used with an LMDB dataset, Intel® Distribution of Caffe* might have to be compiled with `ALLOW_LMDB_NOLOCK` flag to allow concurrent access to database.

## Using CMake

CMake generates (by default) make files which then you can build with. All configuration is passed by command line when running cmake first time. Usually you want to create build directory where you run cmake command from.

Steps to build it:
 1. Set Intel MPI vars with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`) 
 2. Create build directory: `mkdir build` 
 3. Change directory to build: `cd build` 
 4. Run CMake command: `CXX=mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1` 
 5. Go up: `cd ..` 
 6. Build with make: `make -C build -j` 

CMake command downloads newest MKLML library automatically to `/intelcaffe/external/mkl` directory. If you want to use your MKL version you can set Intel MKL vars with `mklvars.sh intel64` script (e.g. `source /opt/intel/mkl/bin/mklvars.sh intel64`). Alternatively, you can set MKLROOT environment variable by yourself to point to MKLML directory, Then, MKLML from your path will be used. MKL version may not be older than 20160514 (look at `__INTEL_MKL_BUILD_DATE` in mkl_version.h).

That should be all. When running with CPU, it is recommended to use MKL blas for best performance. By default it is ATLAS, and you can try with that.


## Using make

The prepared make build system uses single file configuration Makefile.config. 
Here are the steps to build it:
 1. Copy Makefile.config.example with command `cp Makefile.config.example Makefile.config` 
 2. Uncomment three lines in Makefile.config: <br\>
`CPU_ONLY := 1` <br\>
`USE_MPI := 1` <br\>
`CXX := /usr/bin/mpicxx` <br\>
You need to specify the chosen compiler. You can also change the above line to `CXX := mpicxx` and set Intel compiler with `mpivars.sh` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
 3. Build with make: `make all -j`

Everything by default is built in `build` directory.

***
 *Other names and brands may be claimed as the property of others