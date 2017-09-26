There are 3 steps for downloading source code of intel caffe, installing dependencies, building intel caffe and getting images/sec after running benchmark.

1. Get intel caffe source code.
```shell
git clone https://github.com/intel/caffe.git
```

2. install dependencies and build intel caffe.
```shell
cd caffe
scripts/prepare_env.sh
```
3. run benchmark (use alexnet as example).
```shell
scripts/run_benchmark.sh --topology alexnet
```
images/sec performance will be reported at the end.

scripts are verified on the OS below:
1. CentOS 7.4

