This window provides some simple tools for determining the [deadtime](https://github.com/dfujim/bfit/wiki/Deadtime) and controlling how bfit applies the correction. 

* Year and Run: select the run for which we will attempt to calculate the deadtime correction. 
* Find: Run the Minuit minimization using the given inputs to find the best deadtime, scaling factor, or both. 
* Global/local calculation checkbox: switch between using 
    * the deadtime value entered in the textbox for all deadtime calculations, and
    * the scaling factor entered in the textbox to determine the deadtime for each individual SLR run. 
* Activate checkbox: if disabled, don't apply any correction (default)