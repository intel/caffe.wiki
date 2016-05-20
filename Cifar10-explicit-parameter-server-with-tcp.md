## Cifar10 - how to run distributed training with explicit parameter server?

The example here is for educational purpose, so we will try to run it on a single machine, spawning multiple processes communicating with each other.

The basic scenario works like this:

Execute parameter server:

`/path/to/built/tools/caffe param_server --solver=/path/to/proto --listen_address=protocol://*:port`

Execute training processes:

`/path/to/built/tools/caffe train --solver=/path/to/proto --param_server=protocol://address:port`

