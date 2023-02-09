The main purpose of the Fetch tab is to select and prepare the data for fitting. 

[[images/fetch_tab.png]]

From top to bottom, left to right, here is a list of the interactive GUI objects in the tab:

### Specify Files

* **Year spinbox**:
    * Choose the year of the run to select.
    * If focus is present on the box, use the arrow keys to navigate.

* **Run number entry**:
    * Select the next set of runs to fetch. Read [[here|Fetching Sequences and Merging Runs]] for more. 

* **Fetch button**:
    * Load or update all runs entered in the run number entry.
    * Will only fetch runs of the same run mode. Will default to fetching either (A) runs of the same mode as those already fetched, or (B) runs of the same mode as the first run found. 
    * Runs fetched re-use GUI objects for speedup in long-lived instances. This may result in some history being preserved if the same run is loaded after being removed (a feature) but the history is inconsistent if these GUI objects are recycled first by a different run after removal. 
    * Max allowed number of runs fetched: 500

### Fetched run list

* **Select checkbox**:
    * Label displays useful common run info: ID tag (year.number), temperature, magnetic field, HV bias, duration
    * If green: present in fitting tab and will show a point when drawing parameters
    * If white: run removed from fitting tab

* **Rebin spinbox**:
    * Combines data bins (time or freq) by summing counts over N adjacent bins
    * Allows for rebinning the run on draw and (possibly) fitting.
    * Will rebin all runs (not just runs from mode "2"). 

* **Prep Data button**:
    * Allows one to set some data-specific settings
        * Rebin: linked to rebin spinbox (above)
        * Bin omission: omit these bins by index in the final calculation
        * Scan omission: omit the last scan if not complete
        * Baseline flattening: attempt to flatten the baseline by fitting a linear line. Use the input N to decide how many bins are used to determine the baseline. 

* **Label entry**:
    * Enter how the run will be labelled in the figure. 
    * Set defaults in [[menu bar|Labels default]]

* **Data/Fit/Res drawing mode checkboxes**:
    * Check the box to show what you want to draw button to draw when pressed. The checkboxes are drawn stacked in the same window (for each run) regardless of [draw mode](https://github.com/dfujim/bfit/wiki/Drawing). 

* **Draw button**:
    * Draw the checked quantities (see above point).

* **Remove button**:
    * Remove the run from the list of fetched runs. 

### Operations on checked items

* **Force Check State checkbox**:
    * Force all fetched runs to have the same checked state as this checkbox. 
    * Useful for aligning the check states of all runs

* **Data/Fit/Res drawing mode checkboxes**:
    * Same as the check boxes on a run-by-run basis, but applies to all checked runs

* **Toggle All Check States checkbox**:
    * Toggle the checked state of each run

* **Draw button**:
    * Draw all checked runs according to the [draw mode](https://github.com/dfujim/bfit/wiki/Drawing). 

* **Remove button**:
    * Remove all checked runs from the list of fetched runs. 

* **Rebin spinbox**:
    * Apply a rebin to all checked runs.
    * Press enter to apply typed changes. 

* **Bin removal spinbox**:
    * Remove the same bins from all checked runs.
    * Press enter to apply typed changes. 

* **Baseline bins**:
    * Number of bins used in calculating the baseline value when drawing as baseline subtracted or normalized
    * Bins counted from the end of the scan (high freq side)

### Asymmetry Calculation 

* **Asymmetry calculation listbox**:
    * Choose calculation and draw method for the [[asymmetry|Asymmetry Calculation]]. 
    * Default: combined asymmetry
    * Options vary depending on the run mode. 
