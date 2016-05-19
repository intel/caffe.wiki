## Cifar10 - how to train using distributed training

In this 'how to' section, we'll try to explain how to run distributed training on a single machine using local interprocess communication.
The cifar10 is not a network, that scales well with given approach and this example is only for the educational purpose.

### Approaches

There are multiple ways we can set our distributed training. Most of the differences are related to how we distribute data, which we'll discuss in more detail in [Data](Data) subsection.

#### Explicit parameter server

This approach doesn't scale as well as the all reduce approach. However we can expect the explicit parameter server approach to work better for a few nodes (4-10 nodes). Also this approach can use different network protocols.
It can be run using:
  * [[Cifar10 explicit parameter server with tcp|tcp]]
  * [[Cifar10 explicit parameter server with udp|udp]]
  * [[Cifar10 explicit parameter server with MPI|within MPI environment]]

#### All reduce approach with implicit parameter server
The all reduce approach tries to utilize the bandwidth more effectively. In the explicit parameter server approach, the clients are competing for server bandwidth, what will be a bottleneck in the end. With all reduce approach, gradients are accumulated and weights are broadcast by a structure of the tree, what will more effectively use the network resources. Specifically each internal node of the tree will only transmit data 3 times and will receive data 3 times (weights and gradients will be data of the same size).

The all reduce approach can only be run within MPI environment, please take a look at the [[example|Cifar10 all reduce example]]

Basically you can enable distributed training mode using command line option: --param_server=...
The explicit parameter server will expect address with protocol details: (tcp://..., udp://..., mpi://uid).
The all reduce approach doesn't have explicit parameter server and can be run only within mpi, so --param_server=mpi enables this mode. Take a look at the examples for details.

### Data


