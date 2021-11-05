# Dependencies

The following packages/applications are needed prior to [bfit] installation:
- [Python] 3.6 or higher: a dynamically typed programming language. [[install](https://wiki.python.org/moin/BeginnersGuide/Download)]
- [Tkinter] : [Python]'s de facto standard GUI package. [[install](https://tkdocs.com/tutorial/install.html)]

and the following are handelled automatically when retrieving [bfit] from the [PyPI]:

- [argparse] : a parser for command-line options, arguments and sub-commands.
- [bdata] : data structures and algorithms for retrieving/processing [TRIUMF] β-NMR/β-NQR data.
- [iminuit] : a [Jupyter]-friendly [Python] interface for the [MINUIT2] library.
- [Cython] : [C]-language extensions for [Python]. [[install](https://cython.readthedocs.io/en/latest/src/quickstart/install.html)]
- [NumPy] : array programming library for [Python]. [[install](https://numpy.org/install/)]
- [Matplotlib] : comprehensive library for creating static, animated, and
  interactive visualizations in [Python].
- [pandas] : a fast, powerful, flexible and easy to use data analysis/manipulation tool.
- [pytest] : a mature full-featured Python testing tool that helps you write better programs.
- [PyYAML] : a next generation [YAML] parser and emitter for [Python].
- [requests] : an elegant and simple [HTTP] library for [Python],
  built for human beings.
- [SciPy] : fundamental algorithms for scientific computing in [Python].
- [tqdm] : a fast, extensible progress bar for [Python].

# Install Instructions

|  | Command |
|:-- | :--|
From the [PyPI] as user (recommended) | `pip install --user bfit` |
From the [PyPI] as root | `pip install bfit` |
From source | `python3 setup.py install` |

Note that `pip` should point to a (version 3) [Python] executable
(e.g., `python3`, `python3.8`, etc.).
If the above does not work, try using `pip3` or `python3 -m pip` instead.

See [here](https://github.com/dfujim/bfit/wiki/Installing-on-Windows) for installation on windows. 

# Optional Setup

For convenience,
you may want to tell [bfit] where the data is stored on your machine.
This is done by defining two environment variables:
`BNMR_ARCHIVE` and `BNQR_ARCHIVE`.
This can be done, for example, in your `.bashrc` script.
Both variables expect the data to be stored in directories with a particular
heirarchy:

```
/path/
|----bnmr/
|----bnqr/
|-------2017/
|-------2018/
|-----------045123.msr
```

Here, the folders `/path/bnmr/` and `/path/bnqr/` both contain runs
(i.e., `.msr` files) organized into subdirectories by year of aquasition.
In this case, you would set (in your `.bashrc`):

```bash
export BNMR_ARCHIVE=/path/bnmr/
export BNQR_ARCHIVE=/path/bnqr/
```

If [bfit] cannot find the data, it will attempt to download the relavent [MUD]
(i.e., `.msr`) files from <https://cmms.triumf.ca/mud/runSel.html>.
This is the default behaviour for [bfit] installed from [PyPI].

# First Startup 

To launch the GUI from a terminal simply call `bfit`, if this fails, one can also use the alternative syntax `python3 -m bfit`, where `python3` may be replaced with any (version 3) [Python] executable.

# Testing

Testing your installation of [bfit] is accomplished by running 

```
pytest
``` 
within the installation folder. Note that some tests, particularly those involving drawing, fail when run as group in this environment, but they should pass on a second attempt: `pytest --lf`. 

Additionally, results from [bfit] may be compared directly against those from a
number of independently developed applications:

* [bnmr_1f] : A command line tool to analyze CW resonance (1f) measurements
  (written by R. M. L. McFadden).
* [bnmr_2e] : A command line tool to analyze pulsed resonance (2e) measurements
  (written by R. M. L. McFadden).
* [bnmrfit] : A collection of [PHYSICA] scripts for inspecting all types of
  β-NMR data (written by Z. Salman). The scripts have been well-tested through
  over a decade of use, though maintenance of [PHYSICA] has long since ceased.
  Ironically, the fitting capabalities are somewhat minimal.
* [bnmroffice] : A GUI analysis tool for inspecting most types of β-NMR data,
  similar to bfit (written by H. Saadaoui). While used for many years, it is
  currently out-of-date with regards to recent run modes. Similarly, it is no
  longer actively maintained.
* [musrfit] : A popular and powerful analysis tool for time-differential [μSR]
  data. An add-on library for analyzing β-NMR SLR data (written by Z. Salman) is
  available (see the [musrfit documentation]).

These works, as well as number of unpublished ones
(mostly by R. M. L. McFadden and W. A. MacFarlane), were used to test bfit.
When fitting data, most of these codes rely on the [MINUIT2] minimizer
(based on the "classic" [MINUIT] code) provided within the [ROOT] framework.
In this case, the `migrad` minimizer option in [bfit]
(made available through [iminuit]) should be used for the best comparison.

Note that the run header information can be checked against the API provided by
the [TRIUMF] [CMMS] group's online muon data ([MUD]) file "[archive]".
For example, have a look at the header information for [`data/BNMR/2020/040123.msr`].

[Python]: https://www.python.org/
[SciPy]: https://www.scipy.org/
[Cython]: https://cython.org/
[NumPy]: https://numpy.org/
[pandas]: https://pandas.pydata.org/
[Matplotlib]: https://matplotlib.org/
[Tkinter]: https://wiki.python.org/moin/TkInter
[pytest]: https://docs.pytest.org/en/6.2.x/
[PyYAML]: https://pyyaml.org/
[tqdm]: https://github.com/tqdm/tqdm
[requests]: https://requests.readthedocs.io/en/master/
[Jupyter]: https://jupyter.org/
[argparse]: https://docs.python.org/3/library/argparse.html

[YAML]: https://yaml.org/
[C]: https://en.wikipedia.org/wiki/C_(programming_language)
[HTTP]: https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol

[TRIUMF]: https://www.triumf.ca/
[CMMS]: https://cmms.triumf.ca
[MUD]: https://cmms.triumf.ca/mud/
[archive]: https://cmms.triumf.ca/mud/runSel.html
[`data/BNMR/2020/040123.msr`]: https://cmms.triumf.ca/mud/mud_hdrs.php?ray=Run%2040123%20from%20BNMR%20in%202020&cmd=heads&fn=data/BNMR/2020/040123.msr

[PHYSICA]: https://computing.triumf.ca/legacy/physica/
[UBC]: https://www.ubc.ca/
[μSR]: https://en.wikipedia.org/wiki/Muon_spin_spectroscopy
[NMR]: https://en.wikipedia.org/wiki/Nuclear_magnetic_resonance
[muon]: https://en.wikipedia.org/wiki/Muon

[bnmr_1f]: https://gitlab.com/rmlm/bnmr_1f
[bnmr_2e]: https://gitlab.com/rmlm/bnmr_2e
[bnmrfit]: https://gitlab.com/rmlm/bnmrfit
[bnmroffice]: https://github.com/hsaadaoui/bnmroffice
[musrfit]: https://bitbucket.org/muonspin/musrfit
[musrfit documentation]: https://lmu.web.psi.ch/musrfit/user/html/index.html

[mudpy]: https://github.com/dfujim/mudpy
[bdata]: https://github.com/dfujim/bdata

[bfit]: https://github.com/dfujim/bfit
[Pull Requests]: https://github.com/dfujim/bfit/pulls
[Issues]: https://github.com/dfujim/bfit/issues
[PyPI]: https://pypi.org/project/bfit/
[API Reference]: https://github.com/dfujim/bfit/wiki/API-Reference
[API Tutorial]: https://github.com/dfujim/bfit/wiki/API-Tutorial
[GUI Tutorial]: https://github.com/dfujim/bfit/wiki/GUI-Tutorial
[Wiki]: https://github.com/dfujim/bfit/wiki

[ROOT]: https://github.com/root-project/root
[MINUIT]: https://doi.org/10.1016/0010-4655(75)90039-9
[MINUIT2]: https://root.cern/doc/master/Minuit2Page.html
[iminuit]: https://github.com/scikit-hep/iminuit

