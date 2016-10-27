# Guide to multi-node training with Intel® Distribution of Caffe*
This is an introduction to multi-node training with Intel® Distribution of Caffe* framework. All other pages related to multi-node in this wiki are supplementary and they are referred to in this guide. By the end of it, you should understand how multi-node training was implemented in Intel® Distribution of Caffe* and be able to train any topology yourself on a simple cluster. Basic knowledge of BVLC Caffe usage might be necessary to understand it fully. Also be sure to check out the [performance optimization guidelines](Recommendations-to-achieve-best-performance).

## Introduction
To make the practical part of this guide more comprehensible, the instructions assume that you set up a 4-node cluster from scratch. You will learn how to prepare it, how to compile Intel® Distribution of Caffe* and how to run the training.

### Harware and software configuration
Four machines are set up in this guide. Their IP addresses are in the range 192.161.32.1 - 192.161.32.4. The nodes will have Linux CentOS 7.2 64-bit installed.

## How it works
If you are not interested in how multi-node in Intel® Distribution of Caffe* works and just want run it, you can skip to the [practical part](#practical-part).

Intel® Distribution of Caffe* is designed for both single-node and multi-node operation. Here, the multi-node part is explained.

There are two general approaches to parallelization. *Data parallelism* and *model parallelism*. The approach used in Intel® Distribution of Caffe* is the data parallelism.

### Data parallelism
The data parallelization technique runs training on different batches of data on each of the nodes. The data is split among all nodes but the same model is used. One of the nodes, referred to as the parameter server, receives all of the calculated gradients from all other instances, then it applies the weight updates and sends the new weights back to each node. It means that the total batch size in a single iteration is equal to the sum of individual batch sizes of all nodes. The parameter server is not only applying updates and commmunicating but also takes part in the calculation of gradients on its own batch.

**For example**:
A network is trained on 7 nodes. All of them have batch size of `128`. The (total) batch size in a single iteration of the *Stochastic Gradient Descent* algorithm is `7*128=896`.

#### Distribution of data
One approach is to divide your training data set into disjoint subsets of roughly equal size. Distribute each subset into each node used for training. Run the multinode training with data layer prepared accordingly, which means either preparing separate proto configurations or placing each subset in exactly the same path for each node.

An easier approach is to simply distribute the full data set on all nodes and configure data layer to draw different subset on each node. Remember to set `shuffle: true` for the training phase in prototxt. Since each node has its own unique randomizing seed, it will effectively draw unique image subset.

### Communication
In Intel® Distribution of Caffe* multi-node the communication is organized in a binary tree (*all-reduce* approach). This makes the utilization of network bandwidth more efficient than in the case of a centralized parameter server talking to all nodes.

The root of the tree (param server) communicates with two children. Leafs of the tree communicate with a single parent. Intermediate nodes of the tree only talk with two children and a single parent. The transmitted data (weights and gradients) are of the same size.

Before each node can send calculated gradients to its parent, it has to wait for the gradients from its children. The gradients received are added to the computed gradients and sent as a single buffer.

#### Overlap with computation
To minimize the impact of inter-node synchronization, gradients of each single layer are sent as soon as the backward pass of a layer is finished. After backward pass of the last (bottommost) layer is calculated, nodes have to wait for new weights before the next forward pass. When weights arrive from the parent, next iteration begins.

### Snapshots
Snapshots are saved only by the root process. Currently, in order to resume from a snapshot, it has to be copied to all other nodes participating in the training.

### Test phase during training
If test phase is enabled in the solver protobuf file, the root node carries out the test phase. The validation set needs to be present on every machine which have test phase specified in solver protobuf file. This is important because when you want to use the same solver file on all machines instead of working with multiple protobuf files you need to remember about that.

## Practical part
Here starts the practical part. You will finally learn how to set up a cluster, install everything needed, compile Intel® Distribution of Caffe* and start training.

### Set up the cluster
First, you will need a fresh installation of the CentOS 7.2. It can be downloaded free of charge from the official website https://www.centos.org/download. Minimal ISO is enough. You should install it on all 4 nodes. Then, update and install the latest version of packages and security updates on each node:
```bash
yum update
yum upgrade
```

**TIP:** You can also run `yum` with the `-y` option (`yum -y update && yum -y upgrade`) to suppress the prompt asking for confirmation of each and every package to be installed. It will make things faster but it is not recommended. It is always better to know what is being installed.

#### Prepare the system
Before installing Intel® Distribution of Caffe*, you have to get the necessary prerequisites for your operating system. You will need to configure basic tools and install *ansible* software for easy cluster management from single machine.

#### Install tools
On all nodes install Extra Packages for Enterprise Linux repository:
```bash
yum install epel-release
yum clean all
```

Also install Development tools:
```bash
yum groupinstall "Development Tools"
```

Install *ansible* software on your master machine:
```bash
yum install ansible
```

#### Configure ansible and ssh
Chose your master machine (e.g. 192.161.32.1).
Configure Ansible's *Inventory* by adding sections **ourmaster** and **ourcluster** in `/etc/ansible/hosts` and filling in the slave IPs:
```Ini
[ourmaster]
192.161.31.1
[ourcluster]
192.161.32.[2:4]
```

Now, Configure SSH authentication with public key on all slave machines, so that you can log in with ssh without password.
Generate RSA keys on master machine:
```bash
ssh-keygen -t rsa
```

Copy public key to slave machines:
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub 192.161.32.2
ssh-copy-id -i ~/.ssh/id_rsa.pub 192.161.32.3
ssh-copy-id -i ~/.ssh/id_rsa.pub 192.161.32.4
```

Now, you can see if ansible works. If you run on master machine `ansible ourcluster -m ping` the slave machines should respond. Example output might look like this:
```
192.168.31.2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.31.3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.31.4 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Master machine can also ping itself by `ansible ourmaster -m ping` and entire inventory by `ansible all -m ping`.

#### Install dependencies using ansible
With *ansible* installed and ssh configured, now you can easly run commands on an entire cluster with one-line commands. Use this to install packages.
Install required libraries on all nodes by running on master:
```bash
ansible all -m shell -a 'yum -y install python-devel boost boost-devel cmake numpy \
numpy-devel gflags gflags-devel glog glog-devel protobuf protobuf-devel hdf5 \
hdf5-devel lmdb lmdb-devel leveldb leveldb-devel snappy-devel opencv opencv-devel'
```

Download and install Intel® MPI Library which is available as a [stand-alone product](https://software.intel.com/en-us/intel-mpi-library) and as part of the [Intel® Cluster Studio XE](https://software.intel.com/en-us/intel-parallel-studio-xe).
You might have to turn off the firewall on each node (but it is not secure):
```bash
ansible all -m shell -a 'systemctl stop firewalld.service
```
For more information, please visit [Firewalls and MPI](https://software.intel.com/en-us/articles/firewalls-and-mpi).



Additionally you can install helpful tools on all machines (optional):
```bash
ansible all -m shell -a 'yum install -y mc cpuinfo htop tmux screen iftop iperf \
vim ccache cgdb wget'
```

Now, with everything in place, you can move to Intel® Distribution of Caffe* installation.

## Build Intel® Distribution of Caffe*
Detailed instructions on building Intel® Distribution of Caffe* for multi-node can be found on [Multinode-building-with-MPI](Multinode-building-with-mpi) page. If you are lazy just ignore it for now and use the instructions below.

On master machine:
 1. Clone Intel® Distribution of Caffe* in home directory: `git clone https://github.com/intel/caffe.git intelcaffe`
 2. Set up MPI environment with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
 3. Change directory to intelcaffe: `cd intelcaffe`
 4. Create build directory: `mkdir build`
 5. Change directory to build: `cd build`
 6. Run CMake command: `CXX=mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1`
 7. Go up: `cd ..`
 8. Build with make: `make -C build -j` (everything is built in `build` directory).
 9. Synchronize `intelcaffe` directories on the slave machines: `ansible ourcluster -m synchronize -a "src=~/intelcaffe dest=~/"`

**Note**: When you run cmake the Intel® Math Kernel Library for Machine Learning (MKLML) will be downloaded to the `intelcaffe/.external/mkl/` directory.

## Run multinode training
Instructions on how to train CIFAR10 and GoogLeNet are explained in more detail in [Multi-node CIFAR10 tutorial](multinode-cifar10) and [Multi-node GoogLeNet tutorial](Multinode-googlenet). It is recommended to do CIFAR10 tutorial before you proceed. Here, the GoogLeNet will be trained on 4 node cluster. If you want to learn more about GoogLeNet training see the tutorial mentioned above as well.

Before you can train anything you need to prepare the dataset.
It is assumed that you have already downloaded the ImageNet training and validation datasets, and they are stored on all your nodes in `/home/data/imagenet/train` for training set and `/home/data/imagenet/val` for validation set. For details you can look at the **Data Preparation** section of BVLC Caffe examples at http://caffe.berkeleyvision.org/gathered/examples/imagenet.html. You can use your own data sets as well.

Next step is to create machine file `~/mpd.hosts` on master node for controlling the placement of MPI process across the machines:
```ini
192.161.32.1
192.161.32.2
192.161.32.3
192.161.32.4
```

Update your model file `~/intelcaffe/models/bvlc_googlenet/train_val_client.prototxt`:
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
   source: "/home/data/train.txt"
   batch_size: 256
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
   crop_size: 224
   mean_value: 104
   mean_value: 117
   mean_value: 123
   }
   image_data_param {
   source: "/home/data/val.txt"
   batch_size: 50
   new_width: 256
   new_height: 256
   }
 }
 ```

Synchronize the `intelcaffe` directories, change your working directory to `intelcaffe` and start the training process with the following command:
```bash
mpirun -n 4 -ppn 1 -machinefile ~/mpd.hosts ./build/tools/caffe train \
--solver=models/bvlc_googlenet/solver_client.prototxt -param_server=mpi \
2>&1 | tee ~/intelcaffe/multinode_train.out
```

Log from the training process will be written to `multinode_train.out` file.

### Test the trained network

When the training is finished, you can test how your network has trained with the following command:
```bash
./build/tools/caffe test --model=models/bvlc_googlenet/train_val_client.prototxt \
--weights=multinode_googlenet_iter_100000.caffemodel --iterations=1000
```

Look at the bottom lines of output from the above command which contains loss3/top-1 and loss3/top-5. The values should be around `loss3/top-1 = 0.69` and `loss3/top-5 = 0.886`.

For more information about `caffe test` visit Caffe interfaces website at http://caffe.berkeleyvision.org/tutorial/interfaces.html.

***
 *Other names and brands may be claimed as the property of others