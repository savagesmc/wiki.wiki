## Steps to get tensorflow working on windows 10 with the Cuda 9.1 library and the Cudnn 7.0 library

First you have to setup the **windows** environment with all the tools necessary:
* Git
* Cmake (v 3.6)
* Python 3.5.3 (Installed to C:\Python35)
* Python-numpy ('pip install numpy')
* Visual Studio Express 2015

Clone tensorflow and go to the 1.4.1 release

'''
git clone https://github.com/tensorflow/tensorflow
cd tensorflow
git checkout v1.4.1
'''

Follow the steps outlined in: [Tensorflow CMake Instructions](https://github.com/tensorflow/tensorflow/tree/r0.12/tensorflow/contrib/cmake)
