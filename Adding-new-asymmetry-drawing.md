These are the steps needed include a new asymmetry available for drawing. Note that this will not affect any fitting capabilities, only drawing.  

## Update bfit object

The following steps should be taken to modify [`bfit.py`](https://github.com/dfujim/bfit/blob/master/bfit/gui/bfit.py)

1. Add human-readable name to [`asym_dict_keys`](https://github.com/dfujim/bfit/blob/df123866a130ae2d6798fadf0ee6bc1479452844/bfit/gui/bfit.py#L148) dictionary. This will tell bfit what kind of options are available for each run mode. For example, SLR runs are not able to draw the raw scans that you would be able to in 1f mode. 

```python
asym_dict_keys = {'20':["Combined Helicity", 
                        "Split Helicity", 
                        "Combined Normalized", 
                        "Matched Helicity", 
                        "Histograms", 
                        "Positive Helicity", 
                        "Negative Helicity", 
                        ], 
                  # etc ...
                 }
```

Note that the order defines the order in which they are shown in the drop-down menus. 

2. Assign a unique code to each asymmetry type in the [`asym_dict`](https://github.com/dfujim/bfit/blob/df123866a130ae2d6798fadf0ee6bc1479452844/bfit/gui/bfit.py#L241) dictionary

3. If a special y axis title is needed, update the [`ylabel_dict`](https://github.com/dfujim/bfit/blob/df123866a130ae2d6798fadf0ee6bc1479452844/bfit/gui/bfit.py#L288) dictionary



## Update draw function

The following steps should be taken to modify [`fitdata.py`](https://github.com/dfujim/bfit/blob/master/bfit/backend/fitdata.py)

1. In the ['draw'](https://github.com/dfujim/bfit/blob/df123866a130ae2d6798fadf0ee6bc1479452844/bfit/backend/fitdata.py#L196) function, add an option which calculates and draws your new asymmetry type. 

Example:

```python
# plot split helicities, shifted by baseline
elif asym_type == 'hs':
    
    # remove zero asym
    ap = a.p[0]
    an = a.n[0]
    dap = a.p[1]
    dan = a.n[1]
    tag_p = ap!=0
    tag_n = an!=0
    ap = ap[tag_p]
    an = an[tag_n]
    dap = dap[tag_p]
    dan = dan[tag_n]
    
    # subtract last 5 values
    end = np.average(ap[-5:], weights=1/dap[-5:]**2)
    dend = 1/np.sum(1/dap[-5:]**2)**0.5
    
    ap -= end
    dap = ((dend)**2+(dap)**2)**0.5
    
    end = np.average(an[-5:], weights=1/dan[-5:]**2)
    dend = 1/np.sum(1/dan[-5:]**2)**0.5
    
    an -= end
    dan = ((dend)**2+(dan)**2)**0.5
    
    plt.errorbar(figstyle, self.id, x[tag_p], ap, dap, 
            label=label+" ($+$)", **drawargs)
    plt.errorbar(figstyle, self.id, x[tag_n], an, dan, 
            label=label+" ($-$)", unique=False, **drawargs)
```

Notes: 

* The matplotlib functions have all been replaced by those in the [`PltTracker`] object. This object does all the sorting needed so that different tabs don't draw in the same window, and prevents the same run from being drawn twice. Note that it has some different inputs. 
* Because the [`PltTracker`] prevents the same run from being drawn twice, there is also a `unique` input option which prevents the removal of that run (say if you wanted to draw two helicities).

2. Update [`draw_fit`](https://github.com/dfujim/bfit/blob/df123866a130ae2d6798fadf0ee6bc1479452844/bfit/backend/fitdata.py#L813) function if needed. 

[`PltTracker`]: https://github.com/dfujim/bfit/blob/master/bfit/backend/PltTracker.py
