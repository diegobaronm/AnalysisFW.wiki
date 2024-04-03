# AnalysisFW structure
Before we can start modifying the code to run our analysis, we need to understand which parts are meant to be user-configurable. We also need to know how the code works from a user perspective.

## Two layers: Python3 and C++
AnalysisFW was build with two layers:
* 1.0 C++ core code where the user defines the analysis.
* 1.5 A connection layer where the C++ code is exposed to Python3. If you are curious enough... this is where the BOOST::Python library is used. The framework compilation generates a shared library that python can import. We can use the C++ classes from python as Python3 objects.
* 2.0 A Python3 layer that is used to run the code by managing inputs and outputs.

The user is meant to interact with and change **just the first layer.** The second layer is used when running `python3 RunAnalysis.py` and is not meant to be modified.

## Directories structure
Let's first list the directories that are **not meant to be modified.**
* build - this is where the C++ code is compiled.
* install - this is where the C++ code is installed.
* python - this is where the 1.5 layer is stored.
* RunAnalysis - these are the Python3 scripts needed to run AnalysisFW.

Now the directories that contain files that are user configurable:
* include/src - This is where the C++ code making layer 1.0 is located.

# User configurable parts

**VERY IMPORTANT!!!** The only reason to modify other files not mentioned here is because you change your input files structure. 

We will list the files that are user-configurable and what functionalities are included in these files:
* `CLopp.cpp` Is where the weight of the events can be modified by applying experimental scale factors of re-weightings. 
* `Analysis.cpp` Contains the functions that define the selection cuts, fill the histograms, and fill the output TTrees with events.
* `OutputTree.h` and `OutputTree.cpp` This is where the TTrees appended to the output files are defined.
* `Tools.cpp` This file contains functions that serve as tools in other parts of the framework and avoid code repetition.
* `ReweightingTools.h` contains code to define the re-weighting of samples.
* `DeclareHistograms.h` The observables (ROOT histograms) are defined here.
* `HistogramContainer.h` and `HistogramContainer.cpp` This code defines a container class that stores a group of histograms. The histograms can be defined in such a way that they are stored after each cut. Additionally, in the case that the observable is used as a cut, it not only stores the cut-flow but also a histogram that contains all the events that pass the other selection cuts without any requirements on the observable. 
* `VBFBDT.h` is a class that defines the interface with a multi-variate analysis (MVA) technique, in this case a BDT defined in the ROOT::TMVA library. The MVA uses observables defined in the code to perform inference from a pre-trained model.



