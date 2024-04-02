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

# First Job
Let's run over a single sample to test the framework and see what the output looks like. Assuming we are at the top directory level of AnalysisFW we do:
```
cd RunAnalysis # This is the folder where the main script is located.
python3 RunAnalysis.py --singleSample data_2018_0 --verbosity DEBUG --treeName NOMINAL --jobType hnr --j 10 
```

We should get the following output:
![image](https://github.com/diegobaronm/AnalysisFW/assets/18429052/dc65d8b6-8507-42af-9863-63a070737771)

Since we ran in DEBUG mode the output shows quite a lot of information:
* The first message tells us that when running in DEBUG mode the framework only runs in single core.
* It confirms that by passing the argument `--jobType hnr` we produce histograms, ntuples and use the re-weighting.
* The output shows us the location of the `.root` input file and the weights used by the MVA algorithm defined inside AnalysisFW.
* Since this is a Data sample we get a normalisation weight of one.
* AnalysisFW reports how many events are read and how long did it took to run. Two numbers are shown here... more about that later.
* Finally it confirms that the analysis was finalised without problems.

Since we did not pass any specific path through the `--outputDir` option, AnalysisFW stores the outputs under the default path:
`AnalysisFW/Results/<treeName>/`, in our case `AnalysisFW/Results/NOMINAL/`

# Inspecting the first output
We like to use VSCode to steer the AnalysisFW project. You can download this text editor [here](https://code.visualstudio.com).
After opening the AnalysisFW project you will be able to see the output root file `data_2018_0NOMINAL.root` under the results directory:
![image](https://github.com/diegobaronm/AnalysisFW/assets/18429052/c84847b2-8ebe-4bb9-aae5-532ef8031b63)

To explore the output file one can install the [VSCode ROOT extension](https://github.com/albertopdrf/root-file-viewer). After doing so, if we click on the output file we will see that some histograms and two TTrees are inside the file. One can click on some of the histograms to preview them.
![image](https://github.com/diegobaronm/AnalysisFW/assets/18429052/0ba6c19b-b40f-49d1-bdff-3469c5977af3)

