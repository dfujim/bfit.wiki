The main purpose of the Inspect tab is to provide a space where all of the details of a single run can be reviewed. 

[[images/inspect_tab.png]]

From top to bottom, left to right, here is a list of the interactive GUI objects in the tab: 

* **Year spinbox**: 
    * Choose the year of the run to select. 
    * If focus is present on the box, use the arrow keys to navigate. 

* **Run number spinbox**: 
    * Choose the run number to select. 
    * Accepts only real runs (not test runs) since test runs do not inherently specify whether it is a NQR run or an NMR run. 
    * If focus is present on the box, use the arrow keys to navigate. 
    * Autocomplete: Fetches the last run which matches the digits already entered. `max(cast_to_int(glob(entry+'*.msr')))`
    * Merging runs: mash the run numbers together to combine runs. ex: `4061940621` will combine runs `40619` and `40621`.

* **Fetch button**:
    * Retrieves the run from the file system and updates the text boxes for displaying the run info. 
    * Shortcut: `Enter` button

* **Draw button**:
    * Does a fetch (same as the fetch button) then draws the run according to the draw mode. 
    * Shortcut: `Shift+Enter` or `Ctrl+Enter` buttons

* **Run info text box**:
    * Display main run headers.
    * Output varies depending on the run mode. 

* **PPG parameters text box**:
    * Display PPG parameters in the order which they are entered in the MIDAS web interface. 
    * Output varies depending on the run mode. 

* **Camp variables text box**:
    * Display camp variables and some calculated run statistics

* **EPICS variables text box**:
    * Display EPICS variables

* **Rebin spinbox**:
    * Allows for rebinning the run on draw. 

* **Asymmetry calculation listbox**:
    * Choose calculation and draw method for the [[asymmetry|https://github.com/dfujim/bfit/wiki/Asymmetry-calculation]]. 
    * Default: combined asymmetry
    * Options vary depending on the run mode. 

* **Periodic redraw checkbox**:
    * Starts periodically drawing the selected run in the previously selected window associated with the inspect tab. 
    * Redraw stops on figure closure or unchecking the box.
    * Only one run may be periodically redrawn at a time. 

