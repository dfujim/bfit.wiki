Once you have the program up and running, here's how to run bfit at a minimal level. 

# Menu bar

* File
    * Look here for [[load|Load State]]/[[save|Save State]] options as well as [[data|Export Data]] and [[fit|Export Fit]] export options. 
    * The calculators give you access to what [[B0|NQR B0 Calculator]] and [[B1|NMR B1 Calculator]] are for NQR and NMR respectively. 

* Settings
    * The main thing to be aware of is setting the probe species, which is critically important for fitting mode "2" runs. Default is <sup>8</sup>Li. 
    * Also useful are the label defaults which automatically change the legend entries in the drawn figures.

* Draw Mode
    * Set the [[drawing mode|]], which changes the behaviour of all the draw buttons

# Inspect tab

See run headers, statistics, settings. Draw single runs.

* Fetch button: retrieve the data as indicated by the year and run number spinboxes. 
* Draw button: fetch then draw the data. 
* Set the asymmetry type at the bottom of the tab. 


# Fetch tab

Set things up for fitting, draw many runs in batch. 

* Enter a list or range of run numbers to fetch your data. 
* Selected runs for fitting are indicated by the green string of info on the left of each line. 
* The Data/Fit/Res checkboxes change the functionality of the draw button, nothing on the fitting tab is altered. 

# Fit tab

Fit the data. 

* Choose your fitting function in the drop down menu on the top left. 
* Press fit to find the best parameters. 
* Choose the shared/fixed checkboxes to determine how the parameters are treated. 
* The most useful switch (on the right hand side) is the "modify for all", which copies what you type for p<sub>0</sub> or the bounds into all the other corresponding boxes. 
* Draw your fit results using the menus on the right column. "Export" will export all fit parameters and file headers regardless of drawing selection. 