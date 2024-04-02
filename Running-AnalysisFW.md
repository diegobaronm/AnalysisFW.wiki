# Introduction
To run AnalysisFW you need to first go to the `RunAnalysis` directory. There you will find the main python script called `RunAnalysis.py`.

If you run 
```
python3 RunAnalysis.py --help
```
the following description menu will appear
```
usage: RunAnalysis.py [-h] [--samples {MC,Data,All} | --singleSample SINGLESAMPLE | --inputFile INPUTFILE]
                      [--verbosity {INFO,DEBUG}] [--treeName TREENAME] [--jobType {h,n,hn,hr,hnr}]
                      [--outputDir OUTPUTDIR] [--j J]

options:
  -h, --help            show this help message and exit
  --samples {MC,Data,All}
                        Group of samples to run over.
  --singleSample SINGLESAMPLE
                        Run over a single sample.
  --inputFile INPUTFILE
                        Input txt file with a list of samples to run over.
  --verbosity {INFO,DEBUG}
                        Verbosity level.
  --treeName TREENAME   Name of the tree to run over.
  --jobType {h,n,hn,hr,hnr}
                        Type of job to run.
  --outputDir OUTPUTDIR
                        Path of to the directory used to store the processed samples.
  --j J                 Number of cores to use.
```
it gives you instructions on how to run AnalysisFW, depending on what you want to achieve.

For instance, if one needs to run over all the MC samples, just producing histograms, the data is stored in a TTree called NOMINAL, our machine has 10 available cores, and we want to store the outputs in `/our-fav-path/AnaFWOutputs/`, we would do:
```
python3 RunAnalysis.py --samples MC --jobType h --treeName NOMINAL --j 10 --outputDir /our-fav-path/AnaFWOutputs/
```

