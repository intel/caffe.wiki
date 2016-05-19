## Cifar10 - how to train using distributed training

In this 'how to' section, we'll try to explain how to run distributed training on a single machine using local interprocess communication.
The cifar10 is not a network, that scales well with given approach and this example is only for the educational purpose.

### Approaches

There are multiple ways we can set our distributed training. Most of the differences are related to how we distribute data, which we'll discuss in more detail in [Data](Data) subsection.

* explicit param server
* all reduce approach with implicit param server


### Data

