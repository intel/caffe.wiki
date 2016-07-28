# Multinode Training

At the moment our multinode approach targets deep convolutional networks with a high compute time in proportion to the weights memory, like GoogleNet or NiN.

There are two basic approaches at distributed neural networks training: data parallelization and model parallelization. Since the first one behaves better for mentioned above topologies, we focused on squeezing maximum from this approach. Currently we have only completely synchronous approach, which is mathematically equal to single node training. We will experiment with different approaches (asynchronous and not) and you can expect more updates.

Before proceeding to training examples, see tutorial on how to [[build IntelCaffe with MPI support|Building with MPI support]].

Take a look at the specific 'how to' section. Please try cifar examples with multinode running on single machine and then proceed to Googlenet topology.

[[Training cifar10 examples using multiple processes on a single machine|Cifar10 multinode]]

After getting familiar with cifar10 on single machine, dive into how to run GoogleNet on multiple machines.

[[Training googlenet multinode|Googlenet multinode]]
