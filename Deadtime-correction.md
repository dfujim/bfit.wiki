This window provides some simple tools for determining the [deadtime] and controlling how bfit applies the correction. 

* Year and Run: select the run for which we will attempt to calculate the [deadtime] correction. 
* Find: Run the [Minuit](Minuit) minimization using the given inputs to find the best [deadtime], scaling factor, or both. 
* Draw: Plot some diagnostics. 
    * The first is the [split helicity](Split-Helicity) graph, with and without the [deadtime] correction
    * The second is the difference between the two [split helicities](Split-Helicity). Ideally, each helicity should be the mirror image of each other, so the difference should be a flat line. Additionally, the time-average is subtracted from the difference, so the drawn data should be centered about zero. 
* Global/local calculation checkbox: switch between using 
    * the [deadtime] value entered in the textbox for all [deadtime] calculations, and
    * the scaling factor entered in the textbox to determine the [deadtime] for each individual SLR run. 
* Activate checkbox: if disabled, don't apply any correction (default)

[deadtime]: Deadtime