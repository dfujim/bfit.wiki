The main purpose of the Fit tab is to fit the fetched data, and to display the results. Also provides options for exporting and doing some basic processing of the fit results. 

[[images/fit_tab.png]]

From top to bottom, left to right, here is a list of the interactive GUI objects in the tab:

### Fit Function 

* **Fit function listbox**:
    * Select the function whose parameters will be adjusted to best fit the data. 
    * Options vary depending on run mode. 

* **Number of components spinbox**:
    * Indicates the number of selected functions to add in superposition. 

* **Fit button**:
    * Do the fit, draw the results, and display the output to the screen.
    * Shortcut: `Enter` when focus is on tab, or not on the fit results frame. 

* **Constrained Fit button**:
    * Show options for [[constrained fitting|Constrained Fitting]]

* **Set Result as P0 button**:
    * Copy the fitting results to the corresponding initial value. 
    * Useful for global fitting: start with independent fits then set result as p<sub>0</sub>, then fit again with shared parameters. 

* **Reset P0 button**:
    * Reset the initial values to the default guesses provided by the fitting routine. 

### Set Initial Parameters

For each fetched run, the following options are available: 

* **Initial Value button**:
    * Launches a [[graphical interface for setting P0|Graphical P0 Finding]] for the corresponding run.

* **Initial Value entry**:
    * Initial guess for the function optimization

* **Low Bound entry**:
    * Low bound on fitting. Use `-inf` to deactivate.

* **High Bound entry**:
    * High bound on fitting. Use `inf` to deactivate.

* **Fixed checkbutton**:
    * Fix this parameter to the initial value. 
    * Degrees of freedom modified accordingly in both individual and global fits. 

* **Shared checkbutton**:
    * Set a parameter to be shared globally across all runs. The first run will determine the initial parameters. 
    * You cannot fix a shared parameter, instead use the "Modify for all" switch to fix and set the parameters for all runs. 

### Asymmetry Calculation 

* **Asymmetry calculation listbox**:
    * Choose calculation and draw method for the [[asymmetry|Asymmetry Calculation]]. 
    * Default: combined asymmetry
    * Options vary depending on the run mode. 

### Switches

* **Modify for all checkbutton**:
    * Allows user to simultaneously modify inputs and flags for all runs. 

* **Rebin data (set in fetch) checkbutton**:
    * Fitting by default uses asymmetries calculated with rebin = 1. With this flag set to True, the rebin is the value set in the Fetch window. 

* **Set P0 of new run to prior result checkbutton**:
    * If true, set the initial value of newly selected runs to the result of the fitted run with the largest run number. For example, if runs 40001 and 40001 are fetched and fitted, then we fetch 40002, the initial values of 40002 will be the fit results of 40001.

### Restrict x limits

* **Low bound entry**:
    * Fitting will crop the calculated asymmetries such that the corresponding x value is within the desired range. 
    * Use `-inf` to disable

* **High bound entry**:
    * Fitting will crop the calculated asymmetries such that the corresponding x value is within the desired range. 
    * Use `inf` to disable

### Fit Results and Run Conditions

* **Draw button**:
    * Draw the fit parameters selected according to the drawing mode. 
    * Shortcut: `Ctrl+Enter`

* **Compare button**:
    * Draws a window with a table of the fit results and conditions (temperature, field, etc) for easy side-by-side numerical comparison. 

* **Update button**:
    * Re-draw all parameter figures with the corresponding data, as indicated by the axis titles. 
    * Useful for checking on the x dependence of various fit parameters 
    * Warning: this will overwrite any stacks of data that may be drawn.  
    * Shortcut: `Ctrl+u`

* **Export button**:
    * Write the fit results, errors, and run conditions to csv file. 

* **Fit a Model button**:
    * Launches a [[popup for fitting|Model fitting]] the parameters of best fit.

* **x-axis listbox**:
    * Select the variable to draw on the x axis. 

* **y-axis listbox**:
    * Select the variable to draw on the y axis. 

* **Annotation listbox**:
    * Select the variable to draw as an annotation: a text box accompanying each point. 
    * Useful for identifying which run has that strange behaviour.  

* **x axis, y axis, and Annotation buttons**:
    * Create a popup which will allow the user to define their own variables to plot and fit. These variables may be a function of many possible meta-data values (temperature, field, etc) or the fit parameters. 

* **Label entry**
    * Allow for the setting of a label for the drawn parameters, which will prevent over-drawing from other data sets. 

### Program State

* **Save button**:
    * Same as [[menu option|Saving and Loading State]]

* **Load button**:
    * Same as [[menu option|Saving and Loading State]]
    * Shortcut: `Ctrl+o`