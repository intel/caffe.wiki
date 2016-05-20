## Cifar10 - explicit parameter server within mpi environment.

To enable the mpi support for explicit parameter server you need to change the `listen_address` and `param_server` options. I.e like this:

`build/tools/caffe param_server --solver=examples/cifar10/cifar10_full_solver.prototxt --listen_address=mpi://uniq_name`

and for training process:

`build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server=mpi://uniq_name`

Obviously the `uniq_name` must be the same in both cases. However it is not enough, because it would only work if executed in the same MPI COMM_WORLD.

To run both process in the same mpirun, you have to separate executed process with colon, like this:

`mpirun -host localhost -n 1 build/tools/caffe param_server --solver=examples/cifar10/cifar10_full_solver.prototxt --listen_address=mpi://uniq_name : -host localhost -n 4 build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server=mpi://uniq_name`

You can't disconnect or add new training nodes in this scheme. Also to mistake this with all reduce approach with implicit parameter server. The `--param_server=mpi://uniq_name` has to be set with `uniq_name`. If only `--param_server=mpi` is passed, than it will assume the implicit parameter server approach.