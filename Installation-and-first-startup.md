# Installation

Installation is as simple as `pip install bfit`. If you do not have root access, `pip install --user bfit` should work. 

To update to new versions, do `pip install --upgrade --user bfit`. 

You may want to set the environment variables `BNMR_ARCHIVE` and `BNQR_ARCHIVE`. If your files are in the year directory `2018`, then these variables should point to the directory containing all of the year directories. The structure is then

```bash
$BNMR_ARCHIVE/year/file.msr
```

If these are not set, then bfit will fetch files from musr.ca and store them in the default location according to [[bdata|https://github.com/dfujim/bdata]]

# First Startup 

To launch the GUI, simply call 

```bash
bfit
```

in the terminal. If this fails, one can also use the 

```bash
python3 -m bfit
```

syntax, where ``python3`` may be replaced with any python3 executable. 
