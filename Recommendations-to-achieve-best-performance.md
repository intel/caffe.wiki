To achieve best performance with Intel® Distribution of Caffe* on Intel CPU please try the following configurations, and it is strongly recommended to tune the configurations on your specific machine to achieve best performance. 

Hardware / BIOS configuration:

* Make sure that your hardware configurations include fast SSD (M.2) drive. If during trainings/scoring you will observe in logs "waiting for data" - you should install better SSD or reduce batchsize.
* BIOS configurations

CPU name	Intel(R) Xeon(R) CPU E5-2699 v4 @ 2.20GHz	Intel(R) Xeon Phi(TM) CPU 7250 @ 1.40GHz	Intel(R) Xeon(R) Platinum 8180 CPU @ 2.50GHz
Turbo	on	on	on
HT	off	on	on
NUMA	off	off	on
Memory mode	N/A	cache	N/A


