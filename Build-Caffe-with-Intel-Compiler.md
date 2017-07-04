# Build Caffe with Intel Compiler

Builing the caffe with Intel Compiler allows you to take full advantage of the Intel(R) processor. 
This is a step-by-step tutorial for building Intel caffe with MKLDNN library.

## 1.Building Boost library.
- Download the boost from [offical page](http://www.boost.org/users/download/) and unzip it.
- Execute the following commands step by step.
    1. Run `source <compiler root>/bin/compilervars.sh {ia32 OR intel64}` or
    `source <compiler root>/bin/compilervars.csh {ia32 OR intel64}`
    2. `cd <boost root>`
    3. `./bootstrap.sh`
    4. `./b2 install --prefix=<Boost.Build install dir>`
    5. For 32-bit: `./b2 --build-dir=<Boost object directory> toolset=intel stage`
    6. For 64-bit: `./b2 --build-dir=<Boost object directory> address-model=64 toolset=intel stage`

## 2.Update Caffe's code for Intel Compiler supporting.
- We need to add the `-xHost` flag to the compiler flag settings for better performance on Intel(R) processor
  1. Added the `-xHost` to the variable **CXX_HARDENING_FLAGS** on line 373 of /path/to/caffe/Makefile.
  2. Added the `-xHost` to the variable **COMMON_FLAGS** on line 428 of /path/to/caffe/Makefile
  3. Modified the line 46 and 53 to `$(eval CXXFLAGS += -DMKLDNN_SUPPORTED -xHost)` of /path/to/caffe/Makefile.mkldnn

## 3.Build caffe
- cd to `/path/to/caffe` and create the Makefile.config from the Makefile.config.example.
- Set the variable **CUSTOM_CXX** to /path/to/icpc. e.g:`CUSTOM_CXX := /opt/intel/compilers_and_libraries/linux/bin/intel64/icpc
`
- Set the variable **BOOST_ROOT** to /path/to/unzipped_boost_root. e.g:`BOOST_ROOT := /home/user/boost_1_64_0`
- Run `make all -j$(nproc)' to build the caffe.