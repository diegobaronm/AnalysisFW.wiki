AnalysisFW can be installed in Linux or MacOS. Instructions for each case are provided.

We will split our installation in two steps:
1. Pre-requirements installation.
2. AnalysisFW compilation.

## Pre-requirements
### Linux
For linux we recommend the CONDA package manager. To install it please follow the miniconda instructions [here](https://docs.anaconda.com/free/miniconda/). Once installed we can use CONDA to install the remaining packages.

1. Install ROOT.
```
conda config --set channel_priority strict
conda create -c conda-forge --name <my-environment> root
conda activate <my-environment>
```
2. Install CMake
```
conda install cmake
```
3. Install Boost::Python3
```
conda install boost
```

This installs all the packages under the name <my-environment> that you picked in the first step. Every time you want to work with AnalysisFW you have to first load this environment by doing:
```
conda activate <my-environment>
```

### MacOS
We recommend the [homebrew ](https://brew.sh) package manager to install the required packages. To install home-brew please follow the one-liner instruction in their webpage.

1. Install ROOT
```
brew install root
```
2. Install CMake
```
brew install cmake
```
3. Install Boost::Python3
```
brew install boost-python3
```

## AnalysisFW compilation
We will follow two steps:
1. Clone the AnalysisFW repository.
2. Compile AnalysisFW.

These two steps are OS agnostic, since all the required packages are already installed.

1. Clone the repository.
```
git clone https://github.com/diegobaronm/AnalysisFW.git
cd AnalysisFW
```

2. Compile the project.
```
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=install
cmake --build build --target install
```

Well done, you are ready to run AnalysisFW.

