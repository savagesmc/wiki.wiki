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

Follow the steps outlined in: [Tensorflow CMake Instructions](https://github.com/tensorflow/tensorflow/tree/r1.4/tensorflow/contrib/cmake) modified slightly to fix build issues in the windows environment (that will be fixed in the near future.)

* Run Cmake:
```
cd tensorflow\contrib\cmake
mkdir build
cd build
cmake .. -A x64 -DCMAKE_BUILD_TYPE=Release -DSWIG_EXECUTABLE="C:\Program Files\swigwin-3.0.12\swig.exe" -DSWIG_DIR="C:\Program Files\swigwin-3.0.12" -DPYTHON_EXECUTABLE=C:/Python35/python.exe -DPYTHON_LIBRARIES=C:/Python35/libs/python35.lib -Dtensorflow_ENABLE_GPU=ON -DCUDNN_HOME="C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v9.1"
```

* Fix Eigen Namespace issue (will be fixed in future nvcc update by nvidia) refer to [here](https://bitbucket.org/eigen/eigen/pull-requests/351/win-nvcc/diff) for details:
```
vim tensorflow/contrib/cmake/build/external/eigen_archive/unsupported/Eigen/CXX11/src/Tensor/TensorBase.h
```
On lines 839 and 856 of `TensorBase.h` change `TensorBase` to `Eigen::TensorBase`

* Build the tensorflow .whl for installing via pip
```
msbuild /m:4 /p:Configuration=Release tf_python_build_pip_package.vcxprj
```
The /m:4 multi-core option is necessary for the build to complete - otherwise it fails with a heap error.  (Taken from [here](https://github.com/tensorflow/tensorflow/issues/12052))

* Modify python dist_info.py to reflect newer version of cuda and cudnn
```vim
 21 is_cuda_build = True
 22                               
 23 msvcp_dll_name = 'msvcp140.dll'
 24 cudart_dll_name = 'cudart64_91.dll'
 25 cuda_version_number = '9.1'
 26 nvcuda_dll_name = 'nvcuda.dll'
 27 cudnn_dll_name = 'cudnn64_7.dll'
 28 cudnn_version_number = '8'
```

This produced a working installation for me.

```
C:> pip install tf_python\dist\tensorflow_gpu-1.4.1-cp35-cp35m-win_amd64.whl
Processing path\to\tensorflow\tensorflow\contrib\cmake\build\tf_python\dist\tensorflow_gpu-1.4.1-cp35-cp35m-win_amd64.whl
Requirement already satisfied: six>=1.10.0 in c:\python35\lib\site-packages (from tensorflow-gpu==1.4.1)
Requirement already satisfied: numpy>=1.12.1 in c:\python35\lib\site-packages (from tensorflow-gpu==1.4.1)
Requirement already satisfied: wheel>=0.26 in c:\python35\lib\site-packages (from tensorflow-gpu==1.4.1)
Requirement already satisfied: protobuf>=3.3.0 in c:\python35\lib\site-packages (from tensorflow-gpu==1.4.1)
Collecting tensorflow-tensorboard<0.5.0,>=0.4.0rc1 (from tensorflow-gpu==1.4.1)
  Downloading tensorflow_tensorboard-0.4.0rc3-py3-none-any.whl (1.7MB)
    100% |################################| 1.7MB 706kB/s
Requirement already satisfied: enum34>=1.1.6 in c:\python35\lib\site-packages (from tensorflow-gpu==1.4.1)
Requirement already satisfied: setuptools in c:\python35\lib\site-packages (from protobuf>=3.3.0->tensorflow-gpu==1.4.1)
Collecting html5lib==0.9999999 (from tensorflow-tensorboard<0.5.0,>=0.4.0rc1->tensorflow-gpu==1.4.1)
  Downloading html5lib-0.9999999.tar.gz (889kB)
    100% |################################| 890kB 1.2MB/s
Collecting bleach==1.5.0 (from tensorflow-tensorboard<0.5.0,>=0.4.0rc1->tensorflow-gpu==1.4.1)
  Downloading bleach-1.5.0-py2.py3-none-any.whl
Collecting markdown>=2.6.8 (from tensorflow-tensorboard<0.5.0,>=0.4.0rc1->tensorflow-gpu==1.4.1)
  Downloading Markdown-2.6.10.zip (414kB)
    100% |################################| 419kB 1.6MB/s
Collecting werkzeug>=0.11.10 (from tensorflow-tensorboard<0.5.0,>=0.4.0rc1->tensorflow-gpu==1.4.1)
  Downloading Werkzeug-0.13-py2.py3-none-any.whl (311kB)
    100% |################################| 317kB 2.3MB/s
Building wheels for collected packages: html5lib, markdown
  Running setup.py bdist_wheel for html5lib ... done
  Stored in directory: path\to\AppData\Local\pip\Cache\wheels\6f\85\6c\56b8e1292c6214c4eb73b9dda50f53e8e977bf65989373c962
  Running setup.py bdist_wheel for markdown ... done
  Stored in directory: path\to\AppData\Local\pip\Cache\wheels\1e\5a\55\a80b200d12e234d575ad68c1528593d1ce488720b65b24e48c
Successfully built html5lib markdown
Installing collected packages: html5lib, bleach, markdown, werkzeug, tensorflow-tensorboard, tensorflow-gpu
Successfully installed bleach-1.5.0 html5lib-0.9999999 markdown-2.6.10 tensorflow-gpu-1.4.1 tensorflow-tensorboard-0.4.0rc3 werkzeug-0.13

C:>python 
Python 3.5.3 (v3.5.3:1880cb95a742, Jan 16 2017, 16:02:32) [MSC v.1900 64 bit (AMD64)] on win32                                                                                  
Type "help", "copyright", "credits" or "license" for more information.                                                                                                          
>>> import tensorflow as tf
>>> sess = tf.Session()                               
2017-12-17 08:03:48.763991: I tensorflow\core\platform\cpu_feature_guard.cc:137] Your CPU supports instructions
that this TensorFlow binary was not compiled to use: AVX AVX2
2017-12-17 08:03:50.065978: I tensorflow\core\common_runtime\gpu\gpu_device.cc:1030] Found device 0 with properties:
name: GeForce GTX 1050 major: 6 minor: 1 memoryClockRate(GHz): 1.493 pciBusID: 0000:01:00.0 
totalMemory: 4.00GiB freeMemory: 3.31GiB              
2017-12-17 08:03:50.066799: I tensorflow\core\common_runtime\gpu\gpu_device.cc:1120] Creating TensorFlow 
device (/device:GPU:0) -> (device: 0, name: GeForce GTX 1050, pci bus id: 0000:01:00.0, compute capability: 6.1)
```