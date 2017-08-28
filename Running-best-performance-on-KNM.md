Please follow the instructions to run performance on KNM:
1. Set MCDRAM to flat mode
2. Checkout IntelCaffe code (with MKL and MKL-DNN)
3. Add prefix "numactl -m 1" before CAFFE_COMMAND