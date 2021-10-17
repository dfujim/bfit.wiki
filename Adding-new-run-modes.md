Here's how to add a new run mode, making sure that it can be fetched, drawn, and fit properly. 

## 1. Update bdata

Make sure the run mode is recognized properly by [`bdata`] by following [these instructions](https://github.com/dfujim/bdata/wiki/Adding-run-modes). [`bdata`] is used to calculate all asymmetries so it if doesn't know what to do with your run mode, then neither will bfit. 

## 2. Update the inspect tab

The following modification must be made in the [`bfit/gui/tab_fileviewer.py`] file: 

1. Add full name to [`mode_dict`]

```python
mode_dict = {"1c":"Camp Scan", 
             "1d":"Laser Scan", 
             "1e":"Field Scan", 
             # etc ...
             }
```

2. If mode is similar to `1n`, `1d`, or `1e`, in that it may use a number of EPICS variables, add that EPICS variable to the [`mode_epics_var`](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L63) dictionary.

```python
    mode_epics_var = {'1n':'ILE2:BIAS15:VOL',
                      '1d':'ILE2:RING:FREQ:VOL',
                      '1e':'ILE2A1:HH:CUR',
                     }
```

3. Add specific lines to NE data dictionary. These lines should be in the order that are shown in the DAQ webpage to facilitate copying and lookup. 

    1. See [here](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L611) for `20` and `2h` additions
    2. See [here](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L688) for `1f` and `1x` additions
    3. See [here](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L847) for `1w` additions
    4. See [here](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L977) for `1n`, `1d`, `1e`, and `1c` additions
    5. See [here](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L1092) for `2e` additions

## 3. Update fetch tab

The following modification must be made in the [`bfit/gui/tab_fetch_files.py`] file: 

1. Add to [`runmode_relabel`](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fetch_files.py#L57) dictionary

```python
    runmode_relabel = {'20':'SLR (20)', 
                       '1f':'Frequency Scan (1f/1x)', 
                       '1x':'Frequency Scan (1f/1x)', 
                       # etc ... 
                      }
```

These are the titles which are shown in the "Run Mode" box.

2. Add to [`equivalent_modes`](https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fetch_files.py#L66) list

```python
    equivalent_modes = [['1f', '1x'], ['20', '2h']]
```

This list dictates which runs can be fetched together. Otherwise the GUI will try to block the user from fetching these runs simultaneously. 



[`bdata`]: https://github.com/dfujim/bdata/wiki/bdata
[`bfit/gui/tab_fileviewer.py`]: https://github.com/dfujim/bfit/blob/master/bfit/gui/tab_fileviewer.py
[`mode_dict`]: https://github.com/dfujim/bfit/blob/b48c8ee606c914d81ba896182cf9dbd794068ba9/bfit/gui/tab_fileviewer.py#L50
[`bfit/gui/tab_fetch_files.py`]: https://github.com/dfujim/bfit/blob/master/bfit/gui/tab_fetch_files.py