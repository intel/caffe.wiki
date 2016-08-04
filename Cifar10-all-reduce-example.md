## Cifar10 - how to run all reduce distributed training?

The example here is for educational purpose, so we will try to run it on a **single machine**, spawning multiple processes communicating with each other.

Please try some MPI tutorials before proceeding, i.e. [[here|http://mpitutorial.com/tutorials/mpi-hello-world/]].

The basic scenario works like this:

`mpirun -host localhost -n N /path/to/built/tools/caffe train --solver=/path/to/proto --param_server=mpi`

The mpirun (mpiexec) executes N (-n) processes on a comma separated list of hosts (-host). The process it executes multiple times is given as arguments together with command line options (very similar like running Valgrind or GDB).
So `/path/to/built/tools/caffe train --solver=/path/to/proto --param_server=mpi` will be executed N times on a single local host.

There is one difference between running single node and multi-node training: `--param_server=mpi`. It has no particular meaning except, that it executes different training mode. When this flag is passed in this form, the train function will use all available processes in MPI COMM_WORLD to train together using tree scheme to perform all reduce and broadcast operations. Each node will have the settings of prepared solver proto file on each machine. In this example we run all processes on the same machine, so the proto configuration file won't differ. The processes will raise error if caffe is not built with MPI support (see how to [[build IntelCaffe with MPI support|Building with MPI support]]).

Let's see example with existing proto configuration for cifar10.

`mpirun -host localhost -n 4 ./build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server=mpi`

Here we'll run four processes using the same database and each of this process in each iteration we'll get exactly the same batch. Each uses the same proto configuration, so each we'll retrieve the same number of images to create batch for given iteration. Because data is access in parallel and images are not randomized when reading from database, each batch read by each process will be exactly the same. The gradients from all processes are accumulated in implicit data server and scaled properly. Basically it means, that we calculated gradients for total batch size of 400 images (by default the configuration has batch size 100). Since each image is occurs 4 times in this aggregated batch, it basically means that we are running the same training as single node (sum of 4 the same gradients scaled by total number of nodes), while consuming 4 times more resources.

There is always an option where you can shuffle the data in unique way or split the data into disjoint subsets. We'll try the first approach with GoogleNet [[here|Googlenet multinode]]. We'll try to use a Data Server and Remote Data Layer to accomplish something similar in [[this tutorial|RemoteData configuration]].
