## Steps to get tensorflow working on windows 10 with the Cuda 9.1 library and the Cudnn 7.0 library
12/16/2017

First you have to setup the **windows** environment with all the tools necessary:
* [Visual Studio Express 2015](https://www.visualstudio.com/post-download-vs/?sku=xdesk&clcid=0x409&telem=ga)
* [NVidia Drivers](https://www.geforce.com/drivers) (388.19 WHQL)
* [Git (latest)](https://git-scm.com/downloads)
* [Cmake (v 3.6)](https://cmake.org/files/v3.6/cmake-3.6.3-win64-x64.msi)
* [Python 3.5.3](https://www.python.org/downloads/release/python-353/) (Installed to C:\Python35)
* Python-numpy:  `pip install numpy`
* [SWIG (for windows)](http://prdownloads.sourceforge.net/swig/swigwin-3.0.12.zip)

Note you must add `C:\Program Files\swigwin-3.0.12` to _**path**_ environment variable

**The remainder of the steps are run from a Visual Studio 14 Command Prompt**

Clone tensorflow and go to the 1.4.1 release:
```
git clone https://github.com/tensorflow/tensorflow
cd tensorflow
git checkout v1.4.1
```

Follow the steps outlined in: [Tensorflow CMake Instructions](https://github.com/tensorflow/tensorflow/tree/r0.12/tensorflow/contrib/cmake)

Summary:
* run cmake
