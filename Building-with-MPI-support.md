## Building Intel® Distribution of Caffe* with MPI support

Intel® Distribution of Caffe* was built and tested on CentOS 7.

You need to download and install MPI implementation, you have many different implementations to choose from:
* Intel MPI
* MPICH
* Open MPI
* and others

When using Intel MPI, there is no Linux package available and it doesn't sets environment variables. By default it is installed in `/opt/intel` directory, which somewhere contains scripts like: mpivars.sh, mklvars.sh, etc.

MPICH is distributed by packages system, however by default it is not loaded in the system. You need to load it with module command (environment-modules package), i.e. like this: `module load mpi/mpich-x86_64`.


### Using CMake

CMake generates (by default) make files which then you can build with. All configuration is passed by command line when running cmake first time. Usually you want to create build directory where you run cmake command from.

Steps to build it:
* Set Intel MPI vars with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
* Create build directory: `mkdir build`
* Change directory to build: `cd build`
* Run CMake command: `CXX=mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1`
* Go up: `cd ..`
* Build with make: `make -C build -j`

CMake command downloads newest MKL library automatically to `/intelcaffe/external/mkl` directory.
If you want to use your MKL version you can set Intel MKL vars with `mklvars.sh intel64` script (e.g. `source /opt/intel/mkl/bin/mklvars.sh intel64`). MKL version may not be older than 20160514 (look at `__INTEL_MKL_BUILD_DATE` in mkl_version.h).

That should be it. When running with CPU, it is recommended to use MKL blas for best performance. By default it is ATLAS, and you can try with that.


### Using make

The prepared make build system uses single file configuration Makefile.config.
Steps to build it:
* Copy Makefile.config.example with command `cp Makefile.config.example Makefile.config`
* Uncomment three lines in Makefile.config:
 * `CPU_ONLY := 1`
 * `USE_MPI := 1`
 * `CXX := /usr/bin/mpicxx` (you need to know the proper compiler) or change to `CXX := mpicxx` and set Intel compiler with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
* Build with make: `make all -j`

Everything by default is built in `build` directory.

***
 *Other names and brands may be claimed as the property of others