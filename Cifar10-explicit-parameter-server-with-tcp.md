## Cifar10 - how to run distributed training with explicit parameter server?

The example here is for educational purpose, so we will try to run it on a single machine, spawning multiple processes communicating with each other.

The basic scenario works like this:

Execute parameter server:

`/path/to/built/tools/caffe param_server --solver=/path/to/proto --listen_address=protocol://*:port`

Execute training processes:

`/path/to/built/tools/caffe train --solver=/path/to/proto --param_server=protocol://address:port`

You can spawn as many training processes as you want. The proto files in both param_server and train processes should have same topology with the same dimensions. The parameter server won't do any training, so it can be run in parallel to training process on the same machine. If you will define the test network in the parameter server proto configuration, than once per defined iteration it will execute the test phase, halting the whole training process.
The training configuration should not contain test network or it will be tested on every node separately. But let's not worry about that now.

***

Let's try some local experiment with cifar10 example.

Execute this first:

`build/tools/caffe param_server --solver=examples/cifar10/cifar10_full_solver.prototxt --listen_address=tcp://*:7777`

When it is waiting, execute this:

`build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server=tcp://127.0.0.1:7777`

Now it should already training and it should be completely equivalent to single node training. The same batch, the same optimizer, everything. Let's see what it does.

The parameter server listen on address passed by `listen_address` flag. Here it will use tcp protocol, and it will listen on available interface and on tcp port 7777.

The training node has to connect to parameter server, so we need to pass the address, where it listens. The flag `param_server` does that. Passed address means, that it should try to connect using tcp protocol, to loopback ip (we are running this on the same machine) and to the same port 7777.

Now you can add training process any time you want. Run next process:

`build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server=tcp://127.0.0.1:7777`

This will connect to the same parameter server. This process will download its initial parameters from parameter server and first iteration should reflect on that. The loss should already be similar to what first process shows.
The parameter server now will accumulate gradients from both processes, will use configured optimizer to apply them, and will send updated weights back to all clients. This repeats every each iteration, mostly in the background.

What it actually means? It means that now you are running the the training process on effective total batch size 200 (if you did not change the above configuration files). Note that you could define different batch size for each training process, however the server assumes, that each process has the same batch size, and it does scaling only by the cumulative `iter_size` of all nodes. The `iter_size` property in solver file is kind of `batch_size` multiplier. It means, that you run `iter_size` iterations before applying gradients. This is the only way to make training nodes differ in how much computation they actually carry on.

Note that, when you started second training process, it started with data from lmdb database from the beginning, like the first process did. It means that there are different images in total batch, but only if you haven't started them in the same time. If you want to do that, please take a look at data tutorials, how to distribute data, so the total batch is just not a repeated smaller batch.

***

#### How to execute multiple training processes from start?

You can always add extra process, or disable one of already running. But how to make them start at the same time?
There is one way. In parameter server solver proto configuration file you need to add new property:

> multinode_param { <br>
> &nbsp; &nbsp; wait_for_clients: 4 <br>
> }

It means, that parameter won't start until 4 clients will connect. It works only at the beginning, before anything happened.

