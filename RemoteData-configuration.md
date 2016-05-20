## Remote data configuration with cifar10 local example

This is continuation of [[cifar10 tutorials|Cifar10 multinode]]. Any approach can be configured in similar way to use remote data. We'll focus here on [[all reduce approach|Cifar10 all reduce example]].

### Data server

This is provider of the data. It requires proto configuration as well for configuring a data layer, which we'll be used to access data in some format (lmdb, leveldb, image, memory, or chained remote data). The general scheme is, that you have data available on a single node, where you configure data server and each training node will get its data from the server.

At the moment only tcp protocol is supported for communication between data server and training nodes.

Data server is executed in similar manner as training node using caffe tool:

` /path/to/built/tools/caffe data_server --solver=/path/to/data/solver/proto --listen_address=tcp://*:8888 `

Ok, let's see what it does. ** /path/to/built/tools/caffe data_server ** runs a caffe tool mode of data server. Can't mistake this for anything else. The flag ** --solver=/path/to/data/solver/proto ** provides path to solver.prototxt configuration file, although in contrast to train configuration it doesn't need much.

The data_server_solver.prototxt can only have a single line:

> train_net: "examples/cifar10/cifar10_full_train_test_data_server.prototxt"

The path to net configuration. Net configuration doesn't need much as well.

> name: "CIFAR10_data" <br>
>  layer { <br>
> &nbsp; &nbsp; name: "cifar"  <br>
> &nbsp; &nbsp; type: "Data" <br>
> &nbsp; &nbsp; top: "data" <br>
> &nbsp; &nbsp; top: "label" <br>
> &nbsp; &nbsp; include { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; phase: TRAIN <br>
> &nbsp; &nbsp;  } <br>
> &nbsp; &nbsp;  transform_param { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; mean_file: "examples/cifar10/mean.binaryproto" <br>
> &nbsp; &nbsp;  } <br>
> &nbsp; &nbsp;  data_param { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; source: "examples/cifar10/cifar10_train_lmdb" <br>
> &nbsp; &nbsp; &nbsp; &nbsp; batch_size: 25 <br>
> &nbsp; &nbsp; &nbsp; &nbsp; backend: LMDB <br>
> &nbsp; &nbsp;  } <br>
> }

If you have created ** examples/cifar10/cifar10_full_solver_data_server.prototxt ** and ** examples/cifar10/cifar10_full_train_test_data_server.prototxt ** as above, than you can start data server this way:

` build/tools/caffe data_server --solver=examples/cifar10/cifar10_full_solver_data_server.prototxt --listen_address=tcp://*:8888 `

The data server will listen on some local interface on tcp port number 8888. This is important for configuring remote data layer.

### Remote data layer

Now we have to change original proto configuration of the network. We need to replace the training phase data layer to use data from our data server.

> layer { <br> 
> &nbsp; &nbsp;  name: "cifar" <br> 
> &nbsp; &nbsp;  type: "RemoteData" <br> 
> &nbsp; &nbsp;  top: "data"  <br> 
> &nbsp; &nbsp;  top: "label" <br>
> &nbsp; &nbsp;  include { <br> 
> &nbsp; &nbsp; &nbsp; &nbsp; phase: TRAIN <br>
> &nbsp; &nbsp; } <br>
> &nbsp; &nbsp;  remote_data_param { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; address: "tcp://127.0.0.1:8888" <br>
> &nbsp; &nbsp; &nbsp; &nbsp; cache_size: 1 <br> 
> &nbsp; &nbsp;  } <br>
> }

This has to replace the original data layer you have in your network model. There are couple differences. First you need to define type as "RemoteData" and define its own configuration with remote_data_param field.

In the remote_data_param field there is one the most important property to set: 'address'. This is the address of the data server. Since we are running our training locally, this is set to loopback address (127.0.0.1) with port (after ':'), that was set in data server configuration ('listen_address').

The cache size in here is set to one. It basically means, that when training process calculates some iteration on previously downloaded data, it will download the next batch of data in the background. You can set cache_size to 0 for more deterministic behavior, but setting it above 1 makes little sense, unless you have unreliable network, what probably will cause training to be very slow.

***

Note that with remote data layer configured as above, during set up of topology, it will download single batch, which will be used to decide the dimensions of the output of the data layer and consecutively dimensions of input/outputs of all layers. You can define the dimensions by hand in remote data layer, so this extra downloaded batch is not needed. I.e. adding lines like this:

> shape { <br>
> &nbsp; &nbsp; dim: 25 <br>
> &nbsp; &nbsp; dim: 3 <br>
> &nbsp; &nbsp; dim: 32 <br>
> &nbsp; &nbsp; dim: 32 <br>
> } <br>
> shape { <br>
> &nbsp; &nbsp; dim: 25 <br>
> } <br>

If you want to set this, it is probably good idea to copy the dimensions from execution, where it is not set. Wrong setup of the dimensions is undefined behavior and probably will crash.

***

With data layer set as above, you can continue running your cifar example as in previous tutorials. The difference will be, that now each node will calculate the gradients on different data, which will finally make the total batch correct for training. Note that we changed the batch size to 25, with 4 nodes it would make effective total batch size equal to 100. This was changed so the setup would be mathematically equal to training with of single node with batch size 100. However in real life situation it is advised to experiment with big total batch sizes and learning rate. Basically this approach scales better with bigger batch size. Increasing batch size without changing learning rate doesn't help at all, so some tweaking is needed.

### Cache policy

There are two cache policies to configure in Remote Data Layer. The default one is `PULL_CONTINOUSLY` policy. The other policy is `USE_CACHE_WHEN_FULL`. The first one will download the training data during training, the second will download the `cache_size` number of batches of data during topology set up, and will use the cached data during training. The second policy might improve overall performance of training, because the network bandwidth won't be used by data distribution process during training.

Important property to set with this policy is `cache_size`. The remote data layer will download `cache_size` batches of data prior to training. All of the points of data in the cache will be randomized to produce totally new batch each iteration. You should set this to value, that in all nodes will cover total training data.
I.e. if you have `N` images in training data set. You would like to use `K` nodes to train, each configured to process batch of size `B`. The `cache_size` should be set so `K * B * cache_size >= N`. If it is equal, than the training set is split into `K` disjoint sets for each of the `K` nodes. Other cases are a bit random and depend on actual values of the above constants.

You set cache policy by adding line to remote_data_param:

> policy: USE_CACHE_WHEN_FULL