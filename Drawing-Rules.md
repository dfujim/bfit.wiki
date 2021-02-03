This entry covers the drawing behaviour of the program. 

# How

The drawing is handled by the matplotlib python package. The figures that pop up are pure matplotlib windows and bfit does not alter these in any way (other than adding a few attributes to the figure instance to track what is being drawn, and changing some of the connected events). See [[bfit.backend.PltTracker|https://github.com/dfujim/bfit/blob/master/bfit/backend/PltTracker.py]] for details. 

# Where

The figure windows are divided into categories based on where the drawing is being performed from. The categories are as follows: 

* Inspect
* Data
* Fit
* Param
* Periodic

The category of any given figure is evident from the window title at the top.

Here are the rules:

1. Figures are drawn in the last active figure corresponding to its category. One must click within the axis bounds to make a figure active. 
2. If the category does not have an active figure, a new figure is created. 
3. The periodic category can have only one active figure. This figure is pulled from the list of "inspect" figures if there is no active periodic figure. This figure belongs to both "inspect" and "periodic" categories simultaneously. 

# Why

This is meant to streamline window management. No one wants to draw and SLR run on top of the T<sub>1</sub> temperature dependence. Similarly, you may have spent time setting up an overlay of a few plots only to have a mass of data and fit lines accidentally overwrite your work when updating your fits. 