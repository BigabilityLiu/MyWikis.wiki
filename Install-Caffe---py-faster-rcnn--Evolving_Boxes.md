Makefile.config
```
WITH_PYTHON_LAYER := 1
# USE_CUDNN := 1
CPU_ONLY := 1
# CUDA_DIR := /usr/local/cuda
BLAS_INCLUDE := $(shell brew --prefix openblas)/include
BLAS_LIB := $(shell brew --prefix openblas)/lib
WITH_PYTHON_LAYER := 1
```
```
export CPLUS_INCLUDE_PATH="/usr/bin/python" //网上Ubuntu /usr/include/python2.7
export PYTHONPATH=/Users/techcul/Desktop/A.I./caffe-mastere/python:PYTHONPATH
```