## How to use distributed training with GoogleNet?

What we did with cifar10 example, we want use to train GoogleNet. The used approach is the implicit parameter server all reduce in tree structure approach (see [[here|Cifar10 all reduce example]]).

You should try the single example first. See tutorial on official Caffe webpage: http://caffe.berkeleyvision.org/gathered/examples/imagenet.html.

You can use prepared file with list of all hosts you want to use for training with MPI like this: `mpirun --hostfile path/to/host/file ...`. See MPI tutorials for details, i.e. [[here|http://mpitutorial.com/tutorials/mpi-hello-world/]].

**From now on it is assumed, that all nodes are exactly the same. Things to be expected different will be explicitly stated.**
For more details how to run MPI, see MPI tutorial, i.e. http://mpitutorial.com/tutorials/mpi-hello-world/.
By default it uses ssh for internode communication, which means you should configure ssh-keys to connect without passwords: i.e. [[here|http://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/]]

#### With Image Data Layer

First let configure image data layer in `train_val` proto configuration (i.e. `models/bvlc_googlenet/train_val.prototxt`). We need to replace default data layer in GoogleNet model:

> layer { <br>
> name: "data" <br>
> type: "ImageData" <br>
> top: "data" <br>
> top: "label" <br>
> include { <br>
> &nbsp; &nbsp; phase: TRAIN <br>
> } <br>
>  image_data_param { <br>
>  &nbsp; &nbsp; source: "data/ilsvrc12/train.txt" <br>
>  &nbsp; &nbsp; batch_size: 512 <br>
>  &nbsp; &nbsp; shuffle: true <br>
>  } <br>
> }

We change type of data layer and we replace `data_param` with `image_data_param`. The `"data/ilsvrc12/train.txt"` will contain list of all images used for training together with class id. The `shuffle` parameter makes so each node shuffles the images from full training set. Because each node has its own unique randomizing seed, the images in total batch will be random. It may happen, that there will be duplicated image, but since training set is huge, the chance is low and we can assume it won't matter during training. In this case, batch size is set to `512`. We would like to train the GoogleNet with total batch size of 1024 and learning rate equal to 0.08. We want to set batch of individual node to value `B/K`, where `B` is expected total batch size (1024 here) and `K` is number of nodes we want to train with. Here we assume 2 nodes.

The solver definition in `models/bvlc_googlenet/quick_solver.prototxt` should have update learning rate and maximum iteration:

> base_lr: 0.08 <br>
> max_iter: 100000 <br>

We set learning rate to bigger value to use less iterations. This offsets the bigger batch size. We assume to run it for about 80 epochs, so we update iterations to run accordingly (max_iter).

All we have to do now, is to run training:

`mpirun --hostfile path/to/hostfile -n 2 ./build/tools/caffe train --solver=models/bvlc_googlenet/quick_solver.prototxt --param_server=mpi`

#### With Remote Data Layer

See first the [[tutorial with cifar10|RemoteData configuration]].

We need to change the data layer to remote data layer:

> layer { <br> 
> &nbsp; &nbsp;  name: "cifar" <br> 
> &nbsp; &nbsp;  type: "RemoteData" <br> 
> &nbsp; &nbsp;  top: "data"  <br> 
> &nbsp; &nbsp;  top: "label" <br>
> &nbsp; &nbsp;  include { <br> 
> &nbsp; &nbsp; &nbsp; &nbsp; phase: TRAIN <br>
> &nbsp; &nbsp; } <br>
> &nbsp; &nbsp; transform_param { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; mirror: true <br>
> &nbsp; &nbsp; &nbsp; &nbsp; mean_value: 104 <br>
> &nbsp; &nbsp; &nbsp; &nbsp; mean_value: 117 <br>
> &nbsp; &nbsp; &nbsp; &nbsp; mean_value: 123 <br>
> &nbsp; &nbsp; &nbsp; &nbsp; crop_size: 224 <br>
> &nbsp; &nbsp; } <br>
> &nbsp; &nbsp;  remote_data_param { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; address: "tcp://127.0.0.1:8888" <br>
> &nbsp; &nbsp; &nbsp; &nbsp; cache_size: 1252 <br> 
> &nbsp; &nbsp; &nbsp; &nbsp; policy: USE_CACHE_WHEN_FULL <br> 
> &nbsp; &nbsp;  } <br>
> }

Cache size is set so it covers whole ImageNet training data set with policy to cache before training starts.
Except for starting data server on interface as in address, everything else is exactly the same as above.