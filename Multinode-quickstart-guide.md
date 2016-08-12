## Multinode quickstart guide

### Introduction
This quickstart guide provides a basic introduction to the Intel Caffe multinode and includes installation and training process. This is a great starting point if you are brand new to the our framework.
This guide describe configuration for our mini 4 nodes cluster (e.g. 192.161.32.1 - 192.161.32.4) on Linux CentOS 7.2 64-bit, CPU only.

### System installation
Of course, first you will need a fresh installation of the CentOS 7.2. It can be downloaded free of charge from the website https://www.centos.org/download. You can use Minimal ISO. You should install this system on 4 nodes. After all, on each node update and install the latest version of installed packages and security updates with command `yum update && yum upgrade`.

**Important:** You can also run the below command which will not prompt for the packages update and you do not need to type ‘y‘ for accepting the changes. However it is always a good idea to review the changes which is going to take place on the sever specially in production. Hence using the below command may automate the update and upgrade for you but it is not recommended `yum -y update && yum -y upgrade`.

### Prepare system
Before installing Intel Caffe, you must install the necessary prerequisites for your operating system. This will prepare your system for the installation:
* Install on each node:
 * Extra Packages for Enterprise Linux repository with command `yum install epel-release; yum clean all`
 * Development tools `yum groupinstall "Development Tools"`
* Select any node as your control machine (e.g. 192.161.32.1)
* Your machines are gonna be talking over the network via SSH so you must be able to login to other machines without password. We generate RSA keys on control machine and copy them to other machines with commands `ssh-keygen -t rsa`, and copy public key to client machines with commands `ssh-copy-id -i ~/.ssh/id_rsa.pub 192.161.32.2`, `ssh-copy-id -i ~/.ssh/id_rsa.pub 192.161.32.3`, etc. Now you can be able to login to other machines without any password prompt e.g. `ssh 192.161.32.2`
* Install Ansible software for configuring and managing computers on your control machine `yum install ansible`
* Configure Ansible Inventory for client machines, add on control machine section `ourcluster` in `/etc/ansible/hosts` file (e.g. IP address 192.161.32.2 - 192.161.32.4):

> [ourcluster]<br>
> 192.161.32.[2:4]

* Install helper tools (not required) `ansible ourcluster -m shell -a 'yum install mc cpuinfo htop tmux screen iftop iperf vim ccache cgdb wget'`
* Install required libraries `ansible ourcluster -m shell -a 'yum -y install python-devel boost boost-devel cmake numpy numpy-devel gflags gflags-devel glog glog-devel protobuf protobuf-devel hdf5 hdf5-devel lmdb lmdb-devel leveldb leveldb-devel snappy-devel opencv opencv-devel'`
* Download and install Intel® MPI Library which is available as a [stand-alone product](https://software.intel.com/en-us/intel-mpi-library) and as part of the [Intel® Cluster Studio XE](https://software.intel.com/en-us/intel-parallel-studio-xe).
* It is recommended (but not secure) in this tutorial to turn off the firewall on each node with the following command: `ansible ourcluster -m shell -a 'systemctl stop firewalld.service'`.
For more information, please visit [Firewalls and MPI](https://software.intel.com/en-us/articles/firewalls-and-mpi)

### Build Intel Caffe
Steps to build it:
* Download `git clone https://github.com/intelcaffe/caffe.git intelcaffe`
* Set up MPI environment with `mpivars.sh intel64` script (e.g. `source /opt/intel/impi/5.0.3.048/bin64/mpivars.sh intel64`)
* Change directory to intelcaffe: `cd intelcaffe`
* Create build directory: `mkdir build`
* Change directory to build: `cd build`
* Run CMake command: `CXX=mpicxx cmake .. -DBLAS=mkl -DUSE_MPI=1 -DCPU_ONLY=1`
* Go up: `cd ..`
* Build with make: `make -C build -j` (everything is built in `build` directory).
* Use Ansible to make synchronizing `intelcaffe` directories on the remote hosts with command `ansible ourcluster -m synchronize -a "src=~/intelcaffe/ dest=~/intelcaffe/"`

### Running multinode training
Before you can run training you have to prepare training data.
We assume that you already have downloaded the ImageNet training data and validation data, and they are stored on your each node like `/home/data/imagenet/train` for training set and `/home/data/imagenet/val` for validation set, see [Data preparation](http://caffe.berkeleyvision.org/gathered/examples/imagenet.html) for details. You can also use your own data image set.
Next step is create machine file specification `~/mpd.hosts` for controlling process placement with the MPI:
> 192.161.32.1<br>
> 192.161.32.2<br>
> 192.161.32.3<br>
> 192.161.32.4<br>

Update your model file `~/intelcaffe/models/bvlc_googlenet/train_val_client.prototxt`:

> name: "GoogleNet"<br>
> layer {<br>
>   &nbsp;&nbsp;name: "data"<br>
>   &nbsp;&nbsp;type: "ImageData"<br>
>   &nbsp;&nbsp;top: "data"<br>
>   &nbsp;&nbsp;top: "label"<br>
>   &nbsp;&nbsp;include {<br>
>   &nbsp;&nbsp;&nbsp;&nbsp;phase: TRAIN<br>
>   &nbsp;&nbsp;}<br>
>   &nbsp;&nbsp;transform_param {<br>
>   &nbsp;&nbsp;mirror: true<br>
>   &nbsp;&nbsp;crop_size: 224<br>
>   &nbsp;&nbsp;mean_value: 104<br>
>   &nbsp;&nbsp;mean_value: 117<br>
>   &nbsp;&nbsp;mean_value: 123<br>
>   }<br>
>   image_data_param {<br>
>   &nbsp;&nbsp;source: "/home/data/train.txt"<br>
>   &nbsp;&nbsp;batch_size: 256<br>
>   &nbsp;&nbsp;shuffle: true<br>
>   }<br>
> }<br>
> layer {<br>
> &nbsp;&nbsp;name: "data"<br>
> &nbsp;&nbsp;type: "ImageData"<br>
> &nbsp;&nbsp;top: "data"<br>
> &nbsp;&nbsp;top: "label"<br>
> &nbsp;&nbsp;include {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;phase: TEST<br>
>   }<br>
>   transform_param {<br>
>   &nbsp;&nbsp;crop_size: 224<br>
>   &nbsp;&nbsp;mean_value: 104<br>
>   &nbsp;&nbsp;mean_value: 117<br>
>   &nbsp;&nbsp;mean_value: 123<br>
>   }<br>
>   image_data_param {<br>
>   &nbsp;&nbsp;source: "/home/data/val.txt"<br>
>   &nbsp;&nbsp;batch_size: 50<br>
>   &nbsp;&nbsp;new_width: 256<br>
>   &nbsp;&nbsp;new_height: 256<br>
>   }<br>
> }<br>

Change your directory to `intelcaffe` and start the train process with the following command:<br>
`mpirun -n 4 -ppn 1 -machinefile ~/mpd.hosts ./build/tools/caffe train --solver=models/bvlc_googlenet/solver_client.prototxt -param_server=mpi 2>&1 | tee ~/intelcaffe/multinode_train.out`

Log for training process will be written to `multinode_train.out` file. For every 10000 iterations, Intel Caffe will take a snapshot of the current status.
After all, change your directory to `intelcaffe`, and check your results with the following command:<br>
`./build/tools/caffe test --model=models/bvlc_googlenet/train_val_client.prototxt --weights=multinode_googlenet_91k_iter_91000.caffemodel --iterations=1000`

Read loss3/top-1 and loss3/top-5 (e.g. loss3/top-1 = 0.69, loss3/top-5 = 0.886)

For more information about `caffe test` visit [Caffe interfaces website](http://caffe.berkeleyvision.org/tutorial/interfaces.html) website.

For more information, about Intel Caffe multinode please visit our Wiki [[Multinode How to ...?|Multinode---How-to-...?]]