# Slim v1.1.2
This is the smallest Docker image provided by Emily. It is made to contain the essentials for creating solutions for common machine learning problems.
You can download the image using `docker pull ambolt/emily:1.1.2-slim` or just by selecting the image when you create your Emily project.

## Base image
The slim image uses `python:3.8.3-buster` as its base image. It defines the image run with the latest Debian operating system [`debian:buster`] (https://hub.docker.com/_/debian). It also installs and sets up Python version 3.8.3 and installs common Debian packages defined by [`buildpack-deps`] (https://hub.docker.com/_/buildpack-deps/).  
More information about this image can be found on the [Python Docker hub] (https://hub.docker.com/_/python).

## Debian Packages
A full list of the installed Debian packages can be found [here] (slim-debian-packages).
Additional included Debian packages, apart from the ones included in the base image, are:
* python3-dev
* unixodbc-dev
* sudo

## Python Packages
A full list of the installed Python packages can be found [here] (slim-python-packages).
Below notable packages are highlighted along with their functionality:
### Machine Learning
- scikit-learn
  - A machine learning library including common algorithms for:
    - Classification
    - Regression
    - Clustering
    - Dimensionality reduction
    - Preprocessing

### Image Processing
- opencv-python
   - A computer vision library featuring common image processing and machine learning algorithms
- pillow
   - An image processing library
- scikit-image
   - An image processing library

### Natural Language Processing
- nltk
   - A natural language processing toolkit including common language processing and machine learning algorithms
- lemmy
   - A Danish and Swedish lemmatizer (reduce a word to its base or dictionary form)

### Numerical Scientific Computing
- scipy
   - Library for scientific computing including algorithms for:
       - Optimization
       - Linear algebra
       - Integration
       - Clustering
       - Interpolation
       - Signal Processing
       - Image Processing
- numpy
    - Library for multi-dimensional array and matrices including algorithms for linear algebra

### Tabular data processing
- pandas
    - Library for multi-dimensional data analysis and manipulations

### Visualization
- matplotlib
    - Library for data visualization and plotting
- seaborn
    - Library for data visualization and plotting

### Database management
- pysqlite3
    - Python interface to SQLite databases
- sqlalchemy
    - Python interface to SQL databases

### API
- grpcio
    - Library for gRPC communication 
- fastapi
    - Library for creating APIs

### Other
- Jupyter Notebook
   - Interactive web-based notebook for data-science and machine learning workflows


