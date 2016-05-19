## Building caffe with MPI support

Caffe only supports linux and osx systems.

Obviously you need to download and install MPI implementation. You have many different implementations to choose from:
* mpich
* open-mpi
* Intel mpi
* and others

When using Intel mpi, there is no linux package available and it doesn't sets environment variables. By default it is installed in /opt/intel directory, which somewhere contains scripts like: compilervars.sh, mpivars.sh, mklvars.sh, etc. You need source each single one of them.

Mpich is distributed by packages system, however by default it is not loaded in the system. You need to load it with module command (environment-modules package), i.e. like this: module load mpi/mpich-x86_64.


### Using cmake

Cmake generates (by default) make files which then you can build with. All configuration is passed by command line when running cmake first time. Usually you want create build directory where you run cmake command from.

Steps to build it:
* Create build directory, 'mkdir build'
* change directory to build, 'cd build'
* run cmake: 'cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1'
* it should fail here, with an error:

  Currently cxx compiler is: "/usr/bin/c++" The mpi compiler should be use 
  (/usr/bin/mpicxx) Please set mpi compiler manually (CXX=/usr/bin/mpicxx)
 
It means, that your implementation needs to change compiler to prepared wrapper, that sets all flags, libraries, etc by itself.
* remove all the contents of the build directory ('rm -rf *')
* rerun cmake with replaced compiler: 'CXX=/usr/bin/mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1'
Use line from what cmake did prompt in the first line
* go up: 'cd ..'
* build with make: 'make -C build -j 16'

That should be it.



### Using make