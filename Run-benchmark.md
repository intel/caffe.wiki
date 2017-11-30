To achieve best performance please reference to [Recommendations to achieve best performance](https://github.com/intel/caffe/wiki/Recommendations-to-achieve-best-performance) 


* Run benchmark on single node(use alexnet as example).

`scripts/run_benchmark.sh --topology alexnet`

Images/sec performance will be reported at the end. Below is the example of alexnet performance on KNL.

`batch size : 256`

`average time : 321 ms`

`benchmark speed : 797 images/s`

`Scripts are verified on the OSes: CentOS 7.4.`

* Run benchmark on multi nodes(use alexnet as example).
`scripts/run_benchmark.sh --topology alexnet --hostfile /your/path/hostfile --network tcp/opa --netmask your-NIC-name`

Images/sec performance will be reported at the end. Below is the example of alexnet performance on 2 BDWs.

`batch size : 512`

`average time : 349 ms`

`benchmark speed : 1467 images/s`

`Scripts are verified on the OSes: CentOS 7.4.`