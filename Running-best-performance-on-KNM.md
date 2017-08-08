Please follow the instructions to run performance on KNM:
1. Set MCDRAM to flat mode
2. Checkout IntelCaffe code (with MKL and MKL-DNN)
3. Add prefix "numactl -m 1 " before CAFFE_COMMAND

Reference training performance (images/second):

AlexNet: 1224.99

GoogleNet-v1: 326.46

GoogleNet-v2: 218.27

ResNet-50: 112.70

VGG-19: 54.49