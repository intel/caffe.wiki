## Cifar10 - how to run all reduce distributed training?

The example here is for educational purpose, so we will try to run it on a single machine, spawning multiple processes communicating with each other.

The basic scenario works like this:

**mpirun -host localhost -n N /path/to/built/tools/caffe train --solver=/path/to/proto --param_server=mpi**

The mpirun (mpiexec) executes N (-n) processes on a comma separated list of hosts (-host). The process it executes multiple times is given as arguments together with command line options (very similar like running valgrind or gdb).
So **/path/to/built/tools/caffe train --solver=/path/to/proto --param_server=mpi** will be executed N times on a single local host.

There is one difference between running single node and multi-node training: **--param_server=mpi**. It has no particular meaning except, that it executes different training mode. When this flag is passed, the train function will use all available processes in MPI COMM_WORLD to train together. Each node will have the settings of prepared solver proto file on each machine. In this example we run all processes on the same machine, so the proto configuration file won't differ. The processes will raise error if caffe is not built with MPI support.




