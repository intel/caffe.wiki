# Multi-node GoogLeNet #
This is a part of [Multi-node guide](Multinode-guide). It is recommended to start from there.

## Introduction ##
This tutorial explains how to train GoogLeNet. It builds up on the knowledge from the CIFAR10 example. If you have not done it yet, please go back to the Multi-node guide.

You should try the single-node example first. See tutorial on official Caffe webpage: http://caffe.berkeleyvision.org/gathered/examples/imagenet.html.

To specify the hostfile for use with MPI you can use: `mpirun --hostfile path/to/host/file ...`. See MPI tutorials for details, i.e. at http://mpitutorial.com/tutorials/mpi-hello-world/.

**From now on it is assumed, that all nodes are exactly the same. Things to be expected different will be explicitly stated.**

By default, MPI uses ssh for inter-node communication, which means you should configure ssh-keys to connect without passwords. You can see the tutorial at http://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/.


To specify the imagenet dataset in the data layer you can use either lmdb, compressed lmdb or images.
#### With Image Data Layer
If you have chosen to use images, configure image data layer in `train_val` proto configuration (i.e. `models/bvlc_googlenet/train_val_client.prototxt`). You need to replace default data layer in GoogleNet model:
```protobuf
name: "GoogleNet"
layer {
  name: "data"
  type: "ImageData"
  top: "data"
  top: "label"
  include {
    phase: TRAIN
  }
  transform_param {
    mirror: true
    crop_size: 224
    mean_value: 104
    mean_value: 117
    mean_value: 123
  }
  image_data_param {
    source: "data/ilsvrc12/train.txt"
    batch_size: 512
    shuffle: true
  }
}
layer {
  name: "data"
  type: "ImageData"
  top: "data"
  top: "label"
  include {
    phase: TEST
  }
  transform_param {
	mirror: false
    crop_size: 224
    mean_value: 104
    mean_value: 117
    mean_value: 123
  }
  image_data_param {
    source: "data/ilsvrc12/val.txt"
    batch_size: 50
    new_width: 256
    new_height: 256
  }
}
```

Define the type of data layer as `image_data_param`. The `"data/ilsvrc12/train.txt"` will contain list of all images used for training together with class id. The `shuffle` parameter ensures that each node shuffles the images from full training set with a dfferent seed. You can train GoogLeNet with total batch size of 1024 and learning rate equal to 0.06, so set the batch of individual node to a value `B/K`, where `B` is the expected total batch size (1024 here) and `K` is number of nodes you want to train with. Here, 2 nodes are assumed.

The solver definition in `models/bvlc_googlenet/solver_client.prototxt` should have update learning rate and maximum iteration:
```protobuf
net: "models/bvlc_googlenet/train_val_client.prototxt"
test_interval: 1000
test_iter: 1000
test_initialization: false
display: 40
average_loss: 40
base_lr: 0.06
lr_policy: "poly"
power: 0.5
max_iter: 100000
momentum: 0.9
weight_decay: 0.0002
solver_mode: CPU
snapshot: 10000
snapshot_prefix: "multinode_googlenet"
```

All you have to do now, is to run training:
```bash
mpirun --hostfile path/to/hostfile -n 2 ./build/tools/caffe train \
--solver=models/bvlc_googlenet/quick_solver.prototxt --param_server=mpi
```

#### With LMDB
To run with lmdb change a few things in `train_val_client.prototxt`:
```protobuf
layer {
  name: "data"
  type: "Data"
  top: "data"
  top: "label"
  include {
    phase: TRAIN
  }
  transform_param {
    mirror: true
    crop_size: 224
    mean_value: 104
    mean_value: 117
    mean_value: 123
  }
  data_param {
    source: "/home/data/lmdb_compressed/ilsvrc12_train_lmdb"
    shuffle: true
    batch_size: 512
    backend: LMDB
  }
}
layer {
  name: "data"
  type: "Data"
  top: "data"
  top: "label"
  include {
    phase: TEST
  }
  transform_param {
    mirror: false
    crop_size: 224
    mean_value: 104
    mean_value: 117
    mean_value: 123
  }
  data_param {
    source: "/home/data/lmdb_compressed/ilsvrc12_val_lmdb"
    batch_size: 50
    backend: LMDB
  }
}
```

The uncompressed lmdb works the same as compressed, although the compressed should
be
faster.
