Makefile.config
```
WITH_PYTHON_LAYER := 1
# USE_CUDNN := 1
CPU_ONLY := 1
# CUDA_DIR := /usr/local/cuda

BLAS_INCLUDE := $(shell brew --prefix openblas)/include
BLAS_LIB := $(shell brew --prefix openblas)/lib

PYTHON_INCLUDE := /System/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7 \
		/usr/lib/python2.7/dist-packages/numpy/core/include
PYTHON_LIB := /usr/local/Cellar/python/2.7.14_1/Frameworks/Python.framework/Versions/2.7/lib
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/local/Cellar/opencv/3.4.1_1/include
LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/local/Cellar/opencv/3.4.1_1/lib
```
```
export CPLUS_INCLUDE_PATH="/usr/bin/python" //网上Ubuntu /usr/include/python2.7
export PYTHONPATH=/Users/techcul/Desktop/A.I./caffe-mastere/python:PYTHONPATH
```