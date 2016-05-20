## Cifar10 - explicit parameter server with udp protocol.

It all quite the same as running training with [[explicit parameter server with tcp protocol|Cifar10 explicit parameter server with tcp]]. You can just exchange `tcp` protocol in `listen_address` and `param_server` to udp.
But that wouldn't give you much, or actually at the moment you would lose some performance.

There is one benefit from using udp: **multicasting**.

#### How to use multicasting with udp protocol?

**!!! Beware that multicast communication in the distributed training will flood the subnetwork with lot of jumbo packets broadcasted to every node!!!**

The multicast communication uses extra multicast group address. The group address together with its port is passed by the same command line option, but is separated by semicolon. I.e:

`build/tools/caffe param_server --solver=examples/cifar10/cifar10_full_solver.prototxt --listen_address="udp://*:7777;224.1.1.1:7778"`

and for training process:

`build/tools/caffe train --solver=examples/cifar10/cifar10_full_solver.prototxt --param_server="udp://127.0.0.1:7777;224.1.1.1:7778"`

To make it work on the loopback, you have enable multicast on the loopback.