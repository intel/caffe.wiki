To achieve best performance with IntelCaffe on Intel CPU please apply the following recommendations:
 

* With Intel Xeon Phi™ product family - enter BIOS (MCDRAM section) and set MCDRAM mode as `cache`

* With Intel Xeon Phi™ product family - it is recommended to use Linux Centos 7.2 or newer

* Disable [Hyper-treading (HT)](https://en.wikipedia.org/wiki/Hyper-threading) on your platform - those setting can be found in BIOS (CPU section).

* It is recommended to use newest XPPSL software for Intel Xeon Phi™ product family: [https://mic-bld.pdx.intel.com/release/external/XPPSL/] (https://mic-bld.pdx.intel.com/release/external/XPPSL/)

* Some Linux distributions security settings can affect performance (for example Centos 7.2). If this is your case for best performance solution it is recommended to edit /etc/selinux/config file and set selinux to permissive

* Make sure that your hardware configurations includes fast SSD ([M.2](https://en.wikipedia.org/wiki/M.2)) drive. If during trainings/scoring you will observe in logs "waiting for data" - you should install better SSD or reduce batchsize.

* Optimize hardware in BIOS: set CPU max frequency, set 100% fan speed, check cooling system.

* Change prototxt file with network topology to Intel MKL's optimized versions. Caffe includes optimized (for Intel MKL2017) versions of popular prototxt files. Those files have specific engines set for each layer.

* Use [LMDB](https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database) data layer (Using ‘Images’ layer as data source will result in suboptimal performance). Our recommendation is to use 95% compression ratio for LMDB, or to achieve maximum theoretical performance - don't use any data layer. 

* Change batchsize in prototxt files. On some configurations higher batchsize will leads to better results.

* Current implementation uses OpenMP threads. By default the number of OpenMP threads is set to the number of CPU cores. Each one thread is bound to a single core to achieve best performance results. It is however possible to use own configuration by providing right one through OpenMP environmental variables like KMP_AFFINITY, OMP_NUM_THREADS or GOMP_CPU_AFFINITY. For Intel Xeon Phi™ product family we recommend to use OMP_NUM_THREADS = numer_of_corres-2.

* Make sure that there are no unnecesary processes during traning and scoring. IntelCaffe is using all available resources and other processes (like monitoring tools, java processes, network trafic etc.) might impact performance.

