See also the [drawing rules](https://github.com/dfujim/bfit/wiki/Drawing-Rules).

# Draw New

### [Inspect Tab](Inspect-Tab)

Create a new figure window for each run drawn, except the updating run. The updating run is always drawn as stacked. 

### [Fetch Tab](Fetch-Tab)

**Drawing from run list**: Create a new figure window for each run drawn. Fit lines are drawn as stacked in the window of the corresponding data.

**Drawing from operations on checked items button**: Create a new figure window for each set of runs drawn. All selected runs are drawn as stacked within this new window. 

# Draw Stack

### [Inspect Tab](Inspect-Tab)

Draw within the window which last had user focus (last selected). Removes data corresponding to the run which is being drawn, and re-draws it. 

### [Fetch Tab](Fetch-Tab)

**Drawing from run list**: Draw within the window which last had user focus (last selected). Removes data/fit corresponding to the run which is being drawn, and re-draws it. 

**Drawing from operations on checked items button**: All selected runs are drawn as stacked within the window which last had focus. 


# Re-Draw

Similar to stacked mode, but removes all data and fit lines in the figure before drawing. User viewing range is preserved which may cause some issues when changing run modes or asymmetry calculation types. 