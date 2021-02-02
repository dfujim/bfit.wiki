# Dependencies needed pre-install

| Package | Install Instruction |
|:-- | :--|
Cython | `pip3 install --user Cython` |
NumPy | `pip3 install --user numpy` |
| Tkinter for python3 | [Directions](https://tkdocs.com/tutorial/install.html) |
| python version 3.6 or higher | [Directions](https://www.python.org/downloads/) |

# Installation

|  | Command |
|:-- | :--|
Install as user (recommended) | `pip install --user bfit` |
Install as root | `pip install bfit` |

Note that `pip` should point to the python3 version. If the above does not work try `pip3` or `python3 -m pip` instead.

# Optional Setup

You may want to tell bfit where the data is stored. This is done by defining environment variables
`BNMR_ARCHIVE` and `BNQR_ARCHIVE` (for convenience add this to your .bashrc script). The expected file format is as follows: 

    /path/
        bnmr/
        bnqr/
            2017/
            2018/
                045123.msr

In this example, you would set `BNQR_ARCHIVE=/path/bnqr/` to the directory containing the year directories.

If bfit cannot find the data, it will attempt to download the files from [musr.ca](http://musr.ca/mud/runSel.html) according to the defaults set in the [bdata](https://pypi.org/project/bdata/) package. 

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

# Testing your installation 

This software has been tested against a number of other β-NMR analysis codes, particularly the codes of [R.M.L. McFadden](https://gitlab.com/users/rmlm/projects) and [BNMROffice](https://github.com/hsaadaoui/bnmroffice), which were written independently in C++. Both of these projects use the minuit minimizer in determining the least squares fits, so for comparable results choose the "migrad" minimizer in bfit. 

Additionally, physica can be used with the [bnmrfit](https://gitlab.com/rmlm/bnmrfit) script to draw β-NMR data, however the curve fitting has much to be desired. 

The user is also invited to follow the [usage example](https://github.com/dfujim/bfit/wiki/Example-Usage) to confirm their installation is behaving as expected.