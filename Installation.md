AnalysisFW can be installed in Linux or MacOS. Instructions for each case are provided.

We will split our installation in two steps:
1. Pre-requirements installation.
2. AnalysisFW compilation.

## Pre-requirements
### Linux
For linux we recommend the CONDA package manager. To install it please follow the miniconda instructions [here](https://docs.anaconda.com/free/miniconda/). Once installed we can use CONDA to install the remaining packages.

1. Install ROOT using the [conda package manager](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html).
```
conda config --set channel_priority strict
conda create -c conda-forge --name <my-environment> root
conda activate <my-environment>
```
2. Install CMake
```
conda install cmake
```
3.
```
conda install boost
```



### MacOS
We recommend the home-brew package manager to install the required packages.