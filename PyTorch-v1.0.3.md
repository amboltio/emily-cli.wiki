This Docker image provided by Emily includes enables the use of the [PyTorch](https://pytorch.org/) library for Deep Learning solutions. It also includes all the Python packages included in the Emily [Slim](slim-v1.1.2) image and enables GPU accelerated computing via. CUDA.
You can download the image using `docker pull ambolt/emily:1.0.3-pytorch` or just by selecting the image when you create your Emily project.

## Base image
The pytorch image uses `nvidia/cuda:11.0.3-cudnn8-runtime-ubuntu20.04` as its base image.  
It runs with the [Ubuntu 20.04](https://releases.ubuntu.com/20.04/) operating system and includes the [CUDA v11.0.3](https://developer.nvidia.com/cuda-toolkit) and [cuDNN v8](https://developer.nvidia.com/cudnn) runtimes for GPU accelerated computing.
More information about this image can be found on the [Nvidia CUDA Docker hub](https://hub.docker.com/r/nvidia/cuda).

## Debian Packages
A full list of the installed Debian packages can be found [here](pytorch-debian-packages).  
Additional included Debian packages, apart from the ones included in the base image, are:
* python3.8
* python3-dev
* unixodbc-dev
* python3-pip
* sudo

## Python Packages
A full list of the installed Python packages can be found [here](pytorch-python-packages).  
As mentioned previously this image contains the same Python packages as the Emily [Slim](slim-v1.1.2) image.
Additionally the following Python packages are included:
### Deep Learning
- torch(cu110)
    - A Machine and Deep learning library 
- torchvision(cu110)
    - An extension of torch (PyTorch) for Computer Vision
