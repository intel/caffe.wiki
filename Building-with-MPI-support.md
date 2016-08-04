## Building IntelCaffe with MPI support

IntelCaffe only supports Linux and OS X systems.

Obviously you need to download and install MPI implementation. You have many different implementations to choose from:
* Intel MPI
* MPICH
* Open MPI
* and others

When using Intel MPI, there is no Linux package available and it doesn't sets environment variables. By default it is installed in /opt/intel directory, which somewhere contains scripts like: `compilervars.sh, mpivars.sh, mklvars.sh`, etc. After installation you need source each single one of them, e.g. like this: `source /opt/intel/compilers_and_libraries/linux/bin/compilervars.sh intel64;source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64;source /opt/intel/mkl/bin/mklvars.sh intel64`

MPICH is distributed by packages system, however by default it is not loaded in the system. You need to load it with module command (environment-modules package), i.e. like this: `module load mpi/mpich-x86_64`.


### Using CMake

CMake generates (by default) make files which then you can build with. All configuration is passed by command line when running cmake first time. Usually you want create build directory where you run cmake command from.

Steps to build it:
* Set Intel compiler with `compilervars.sh intel64` script (e.g. `source /opt/intel/compilers_and_libraries/linux/bin/compilervars.sh intel64`)
* Set Intel MPI vars with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
* Create build directory: `mkdir build`
* Change directory to build: `cd build`
* Run CMake command: `CXX=mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1`
* Go up: `cd ..`
* Build with make: `make -C build -j`

That should be it. When running with CPU, it is recommended to use MKL blas for best performance. By default it is ATLAS, and you can try with that. You can try it with GPU in the same manner as single node without MPI.


### Using make

The prepared make build system uses single file configuration (Makefile.config - example is in Makefile.config.example). All you need to do is to uncomment two lines:
* `USE_MPI := 1`
* `CXX := /usr/bin/mpicxx` (you need to know the proper compiler) or change to `CXX := mpicxx` and set Intel compiler with `compilervars.sh intel64` script (e.g. `source /opt/intel/compilers_and_libraries/linux/bin/compilervars.sh intel64`)

Everything by default is built in `build` directory.