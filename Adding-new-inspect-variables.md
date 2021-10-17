Every now and then there is a new variable which you want to show in the inspect tab. Here's how to do that. 

## 1. Update bdata

* If the variable is not in the `bdata.dkeys` dictionary, add it ([see how](https://github.com/dfujim/bdata/wiki/Adding-dkeys)). 
* Push a new update once that's done, if changes were made ([see how](https://github.com/dfujim/bdata/wiki/Pushing-updates)).
* Update the bdata dependency in [`setup.py`](https://github.com/dfujim/bfit/blob/master/setup.py). This is in the [`install_requires`](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9:/setup.py#L59) list:

```python
install_requires = ['cython >= 0.28', 'numpy >= 1.19', 'tqdm >= 4.25.0', # etc ...
                   ]
```

# 2. Update inspect tab

1. Open [`bfit/gui/tab_fileviewer.py`](https://github.com/dfujim/bfit/blob/master/bfit/gui/tab_fileviewer.py)
2. We are going to edit the `_get_data` function. There are four dictionary/list pairs to choose from, ID'd by their cardinal positions ex: `data_nw` (top left box) and `key_order_nw`. The dictionary (`data_nw`) defines the title and values whereas the list (`key_order_nw`) defines what order the dictionary is displayed. 

| Box position | Box Title |
| --- | --- |
| NW | Run Headers |
| NE | PPG | 
| SW | CAMP and Stats | 
| SE | EPICS |