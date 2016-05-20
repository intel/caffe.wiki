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
> &nbsp; &nbsp;  top: "data"    <br>                                                                  
> &nbsp; &nbsp;  top: "label"  <br>                                                                   
> &nbsp; &nbsp;  include {    <br>                                                                    
> &nbsp; &nbsp; &nbsp; &nbsp; phase: TRAIN          <br>                                                         
> &nbsp; &nbsp;  }          <br>                                                                      
> &nbsp; &nbsp;  remote_data_param {          <br>                                                    
> &nbsp; &nbsp; &nbsp; &nbsp; address: "tcp://127.0.0.1:8888"     <br>                                           
> &nbsp; &nbsp; &nbsp; &nbsp; cache_size: 1 <br>                                                             
> &nbsp; &nbsp;  }               <br>                                                 
> }

### Cache policy


***

***

***
