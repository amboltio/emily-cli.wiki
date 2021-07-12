This Docker image provided by Emily includes enables the use of the [Tensorflow](https://www.tensorflow.org/) library for Deep Learning solutions. It also includes all the Python packages included in the Emily [Slim](slim-v1.1.2) image and enables GPU accelerated computing via. CUDA.
You can download the image using `docker pull ambolt/emily:1.0.3-tensorflow` or just by selecting the image when you create your Emily project.

## Base image
The tensorflow image is similar to the [pytorch](pytorch-v1.0.3) image in all regards, including Python and Debian packages, apart from installing the Python packages needed to use [Tensorflow](https://www.tensorflow.org/) instead of [PyTorch](https://pytorch.org/).

## Debian Packages
A full list of the installed Debian packages can be found [here](pytorch-debian-packages). 

## Python Packages
### Deep Learning
- tensorflow_gpu
    - A Machine and Deep learning library 
