This section contains a mini-tutorial that aims to familiarise the user with AnalysisFW. It helps the user to understand how to modify the code to perform analysis.

# What we will do
In this tutorial we will:
1. First, understand what the example code shipped with AnalysisFW does.
2. Define a new observable, _METProjectionClosestLepton_ , the projection of the missing energy transverse into the closest object, between the tau or muon, in the transverse plane.
3. Define a function to calculate this observable.
4. Define a new selection cut using the new observable.
5. Add this observable to the list of stored variables when running ntuples.

## 1. A short tour of base AnalysisFW

All AnalysisFW heavy lifting takes place inside `CLoop.cpp` where the `Loop` [method](https://github.com/diegobaronm/AnalysisFW/blob/1f3eca82c598689a0594fc04f38bfd205c4cf5e4/src/CLoop.cpp#L9) is defined. Is in here where after some initial configuration steps the code loops event by event. And also where the job type is defined: just creating histograms, just create ntuples or both.

<img width="583" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/5a41831f-2198-461d-9f58-a6b468a4a1e9">

The following block of code calculates a user-defined re-weighting depending on:
* A kinematic region criterion. In this case the centrality of the di-lepton system defined in the `z_centrality variable`.
* The type of MC sample. In the example code the re-weighting depends on the MC sample generator (SHERPA,MADGRAPH,POWHEG+PYTHIA).

<img width="724" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/29e5115c-bdd9-42e5-8c03-cde57800ff00">

After this, when the `eventWeight` is finally calculated, AnalysisFW fills the observables and the TTrees --- depending on which type of job we are running.

<img width="724" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/765ed235-5224-40bb-9169-8d13c71a439f">

Now is a good time to talk about the observables. These are defined in the `DeclareHistograms.h` [file](https://github.com/diegobaronm/AnalysisFW/blob/1f3eca82c598689a0594fc04f38bfd205c4cf5e4/include/DeclareHistograms.h#L2).

In AnalysisFW one can define two types of observables:
* ROOT 1D/2D histograms and in general any ROOT container. In the example code we defined two TH1F histograms.
<img width="724" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/26f9c06d-5fa7-43be-a577-d0828eab9d6b">

* `HistogramContainer` objects which are collections of 1D histograms. These containers are ideal to automatically save an observable over a cut-flow analysis. Several of them are defined in the example code.
<img width="984" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/c6f79ac7-3e0a-4c2b-b409-45a46817898c">

We will give more details about how to use the `HistogramContainer` later. Let's now come back to line 83 in [CLoop.cpp](https://github.com/diegobaronm/AnalysisFW/blob/1f3eca82c598689a0594fc04f38bfd205c4cf5e4/src/CLoop.cpp#L83) where AnalysisFW fills the observables. `Fill` is the function where the analysis is defined. We can locate its definition in [Analysis.cpp](https://github.com/diegobaronm/AnalysisFW/blob/1f3eca82c598689a0594fc04f38bfd205c4cf5e4/src/Analysis.cpp#L10).

The first few lines demonstrate how to calculate new variables and define some "base" selections depending on the number of muons, taus, their electric charges, trigger decisions, etc.
<img width="818" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/8c03de47-3bf1-4186-83b7-a53f488f028e">

Then, one of the main parts of AnalysisFW is defined: a group of cuts or selection requirements.
<img width="712" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/2919addd-616b-4d4d-b809-12222fc59df0">

The cut-flow sequence is the following:
* L63: Defines a vector where the decisions for each cut are stored.
* L65-71: Check each selection, one by one, and when the event passes stores changes the value from 0 to 1.
* L75-79: Defines an additional vector, `cutsVector`, with an additional one. This is used to save events that only pass the "base" selection.
* L80: `passedAllCuts` to know which events pass all the selections.
* L81: `notFullCutsVector` this vector stores two numbers, the first for events that passed the "base" selection and the second for the ones that passed all the cuts.

Let's make a short pause to mention that "raw" histograms can be filled and saved manually as in the following snippets of code.

<img width="597" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/cb52cbb1-d16b-4c14-a50f-dadd4592ce5e">
<img width="597" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/058ff202-e91f-44f4-8555-d2a82ead8def">

Coming back to the `HistogramContainer` objects... we fill these ones in the following lines:
<img width="1059" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/1c5f3032-166c-4c5a-b3bf-e1558018a38f">

quite a lot of things are happening here. Let's explain some features of the `HistogramContainer` workflow.
1. When defining these objects a set of parameters is used. From left to right: the base name for the histograms, the tittle for all the histograms, the number of bins, the first bin left edge, the last bin right edge, a vector of strings to create the histograms names, an optional string if the observable is one of the cuts.
So given our example code,
<img width="993" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/3987ba20-e59f-4a21-8ff4-59129c1e72b6">

<img width="993" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/aa577222-82e5-49cb-8c4a-13f8cbb88c18">
 
this generates the following histograms:
```
ljet0_pt                   # THE jet_0_pt OBSERVABLE AFTER ALL CUTS BUT jet_0_pt CUT IS APPLIED
ljet0_pt_basic             # THE jet_0_pt OBSERVABLE AT THE "BASIC" SELECTION LEVEL
ljet0_pt_basic_dphi        # THE jet_0_pt OBSERVABLE AFTER EACH CUT IS APPLIED
ljet0_pt_basic_dphi_ptl
ljet0_pt_basic_dphi_ptl_tpt
ljet0_pt_basic_dphi_ptl_tpt_j1pt
ljet0_pt_basic_dphi_ptl_tpt_j1pt_mjj
ljet0_pt_basic_dphi_ptl_tpt_j1pt_mjj_mtl

ljet1_pt_basic             # THE jet_1_pt OBSERVABLE AT THE "BASIC" SELECTION LEVEL
ljet1_pt_basic_dphi        # THE jet_1_pt OBSERVABLE AFTER EACH CUT IS APPLIED
ljet1_pt_basic_dphi_ptl
ljet1_pt_basic_dphi_ptl_tpt
ljet1_pt_basic_dphi_ptl_tpt_j1pt
ljet1_pt_basic_dphi_ptl_tpt_j1pt_mjj
ljet1_pt_basic_dphi_ptl_tpt_j1pt_mjj_mtl

bdtScore_basic             # THE bdtScore OBSERVABLE AT THE "BASIC" SELECTION LEVEL
bdtScore_basic_all         # THE bdtScore OBSERVABLE AFTER ALL CUTS ARE APPLIED
```

2. At this point it should be clear that the number of cuts, including the base selection, should match the size of the `cutNames` vector.
3. If the observable is a cut, when we define the HistogramContainer object we should include a string included in `cutNames` as the final parameter.
4. When filling a `HistogramContainer` we should pass a `cuts` vector consistent with the definition of the HistogramContainer object.

We are finally prepared to start modifying AnalysisFW!

## 2. Define a new observable
We want to define a new observable: the projection of the missing energy transverse into the closest object (tau or muon), in the transverse plane.

Since we will later use the new observable as a selection cut, the best container to hold the new observable is a `HistogramContainer`.
We add the new observable in `include/DeclareHistograms.h`:
<img width="1265" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/04ed3487-ad43-4120-992a-b42b37e0a16c">

Notice how we added the `"metproj"` string at the end of the container definition. This string will be later used to identify the cut based on this observable. Also since this is a projection, we have chosen to define our histograms between -200 GeV and 200 GeV, with 100 bins. This means each bin has a 4 GeV width.

The structure we expect to produce with this definition is:
```
projec_closest_lep                   # THE projec_closest_lep OBSERVABLE AFTER ALL CUTS BUT projec_closest_lep CUT IS APPLIED
projec_closest_lep_basic             # THE projec_closest_lep OBSERVABLE AT THE "BASIC" SELECTION LEVEL
projec_closest_lep_basic_dphi        # THE projec_closest_lep OBSERVABLE AFTER EACH CUT IS APPLIED
projec_closest_lep_basic_dphi_ptl
projec_closest_lep_basic_dphi_ptl_tpt
projec_closest_lep_basic_dphi_ptl_tpt_j1pt
projec_closest_lep_basic_dphi_ptl_tpt_j1pt_mjj
projec_closest_lep_basic_dphi_ptl_tpt_j1pt_mjj_mtl
```

## 3. Define a new function/tool

Now let's define the variable in the code we will use to fill the histograms in `metProjecClosestLepContainer`.

We could just calculate the MET projection directly in `Analysis.cpp` and then fill the histograms. However, to keep the code clean and since this is not a trivial variable, we will define a function called `metProjectionClosestLepton` inside `Tools.cpp` and then call it from `Analysis.cpp `.

Firt we define the function inside `Tools.cpp`,
<img width="930" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/4182e1b4-db4a-482b-a41a-391f1b09d5f4">

next, we add a forward declaration in `Analysis.cpp`
<img width="1288" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/9f88ebee-8302-46ad-82f6-2049c875a700">

and finally, we define a new variable inside the `Fill` function using our previously defined tool:
<img width="857" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/354997bc-6e73-472f-b204-5ad0a234f878">

## 4. Define a new selection cut

Since we now have our variable of interest `metProjecClosestLep`, we can use it to define a selection cut.

First, we need to add one more element to the cuts vector. Then, we define the appropriate selection cut and make it change the last element in the `cuts` vector when the event passes the selection.

<img width="857" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/13dfc1b1-0774-4240-85e5-6a852206b59e">

Let's now fill our `metProjecClosestLepContainer` with the variable of interest.

<img width="857" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/e6df5d75-4325-4d10-bbae-928eeb19f11c">

Wait! One more thing... since we have added a new cut we need to go to `DeclareHistograms.h` and add the cut string `metproj` to the `cutNames` vector.

<img width="857" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/82f24d86-ca95-40ce-89a9-4bd277a73086">

Congrats! We added a new selection cut to AnalysisFW! 
The full list of changes can be seen [here](https://github.com/diegobaronm/AnalysisFW/compare/main...Tutorial).

## 5. Add a new variable to the output TTree

To add our new variable to the output TTree we need to modify the code in the [FillTree](https://github.com/diegobaronm/AnalysisFW/blob/03fa461bfe3510b9d192c706f9ee1fe804018da2/src/Analysis.cpp#L122) function and the `OutputTree.h/OutputTree.cpp` files.

Let's first add our new variable in the `FillTree` function

<img width="915" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/48b41031-6823-49b9-b4f2-613afaa80381">

next, we need to add a member variable that will hold the value of `metProjecClosestLep`. We do this inside `OutputTree.h`
<img width="915" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/1023e046-b9fd-41ce-9796-950e426c6e0c">

After this step, we go to `OutputTree.cpp` and add a new branch called `metProjection` to the TTree. We also associate this branch with the value of the member variable `m_metProjection`.

<img width="915" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/1045bfd8-b7d3-468f-b0e3-209c8e289bc9">

Finally, we connect the variable defined inside `Analysis.cpp` and the TTree variables:
<img width="915" alt="image" src="https://github.com/diegobaronm/AnalysisFW/assets/18429052/f6263960-d67e-4ec3-bdef-e6dbe446e93c">


That's it! We added a new variable to the output TTrees.

If you want to have a look at all the changes, they can be found [here](https://github.com/diegobaronm/AnalysisFW/commit/54e150a5796136f82cbacf03fca477a4b4a92a94).

# Extra: add a re-weighting function
