## Cifar10 - how to train using distributed training

In this 'how to' section, we'll try to explain how to run distributed training on a single machine using local interprocess communication.
The cifar10 is not a network, that scales well with given approach and this example is only for the educational purpose.
Before you start distributed training, please follow [single node tutorial for cifar10](http://caffe.berkeleyvision.org/gathered/examples/cifar10.html). You need to have all of that prepared before you can proceed further.

### Approaches

There are multiple ways we can set our distributed training. Most of the differences are related to how we distribute data, which we'll discuss in more detail in [Data](#Data) subsection.

#### Explicit parameter server

This approach doesn't scale as well as the all reduce approach. However we can expect the explicit parameter server approach to work better for a few nodes (4-10 nodes). Also this approach can use different network protocols.
It can be run using:
  * [[tcp|Cifar10 explicit parameter server with tcp]]
  * [[udp|Cifar10 explicit parameter server with udp]]
  * [[within MPI environment|Cifar10 explicit parameter server with MPI]]

We will try to add different protocols to the scheme below and make it more configurable so it is possible to use it to simulate explicit parameter server. In words, this scheme is already obsolete.

#### All reduce approach with implicit parameter server
The all reduce approach tries to utilize the bandwidth more effectively. In the explicit parameter server approach, the clients are competing for server bandwidth, what will be a bottleneck in the end. With all reduce approach, gradients are accumulated and weights are broadcast by a structure of the tree, what will more effectively use the network resources. Specifically each internal node of the tree will only transmit data 3 times and will receive data 3 times (weights and gradients will be data of the same size). This should scale above 16 nodes.

The all reduce approach can only be run within MPI environment, please take a look at the [[tutorial how to train cifar10|Cifar10 all reduce example]].

Basically you can enable distributed training mode using command line option: --param_server=...
The explicit parameter server will expect address with protocol details: (tcp://..., udp://..., mpi://uid).
The all reduce approach doesn't have explicit parameter server and can be run only within mpi, so --param_server=mpi enables this mode. Take a look at the examples for details.

### Data

This very important part of distributed training. The data parallelization technique basically runs separate training instances on different batch of data. Implicit or explicit parameter server will receive calculated gradients from all instances, which then will be applied to current weights. It means that total batch size is equal to sum of batch sizes of all nodes.

##### How to distribute data?

The best approach is to divide your training data into disjoint subsets of roughly equal size. Distribute each subset into each node used for training. Run the multinode training with data layer set for prepared data, which means either preparing separate proto configurations or placing each subset in exactly the same location for each node. This is preferred, because you won't need to spend time on any data distribution in consecutive trainings.
When distributing data this way, you can use any kind of data layer in topology configuration.

Similar setup is to just distribute full data on each node and configure data layer to draw different subset on each node. When training on images, you can use ImageData layer, which have a configurable shuffle parameter. Since each node has its own unique randomizing seed, it will effectively draw unique image subset. For other data or lmdb/leveldb data layers, you have to randomize data when creating database differently on each node. For ImageData approach, please take a look at the [[example with googlenet|Googlenet multinode]]

To make things simpler, we added RemoteData layer and DataServer, which can simulate above configurations. Please take a look at [[configuring RemoteData example|RemoteData configuration]] for further details.

