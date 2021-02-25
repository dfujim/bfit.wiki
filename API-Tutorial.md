The bfit API is designed to provide some basic functionality needed for the specifics of the data collected. These largely include fitting functions for both pulsed and continuous implantation, as well as a few helper functions to aid in sharing parameters and accessing the [minuit] minimizer. In the following example we will load an SLR run, fit it with a pulsed stretched exponential function. We will then load a second and fit both with shared amplitudes. 

# Fetching data with [bdata]

First we need to get our data loaded into python. This is most easily done with the [bdata] package, which can be done in the following way. 

```python
import bdata as bd
import matplotlib.pyplot as plt

# turn on interaction plotting
plt.ion()

# read the file
data = bd.bdata(40308, 2020)

# get the time, asymmetry, and error using the combined asymmetry
t, a, da = data.asym("c")

# draw the asymmetry to see what we're doing
plt.errorbar(t, a, da, fmt='.')
```

which results in the following figure: 

[[images/Figure_1.png]]

with the x-axis as time and the y-axis as asymmetry. 

# Fitting a single run

We then need to get the fit function, and tell it which probe and beam on duration were used. We will use the minuit object provided by bfit to do the minimization, however any python minimizer can be used (for example, [curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html)). It may be useful to check out the API reference for the [pulsed stretched exponential function](https://github.com/dfujim/bfit/wiki/Pulsed-Streched-Exponential-Function) and the [minuit wrapper](https://github.com/dfujim/bfit/wiki/Minuit).

Continuing from where we left off in the last section, 

```python
from bfit import minuit, pulsed_strexp

# set the pulse fit function details
li_lifetime = bd.life.Li8
pulse_length = data.get_pulse_s() 
p_str_exp = pulsed_strexp(li_lifetime, pulse_length) # this is your fit function 

# do the fit with minos errors
m = minuit(p_str_exp, t, a , dy=da, start=[1, 0.5, 0.1])
m.migrad()
print(m.minos())
print(m.params)
par = m.np_values()

# draw the fit
plt.plot(t, p_str_exp(t, *par), 'k', zorder=10)
```

The terminal output is: 

```
┌──────────────────────────────────┬──────────────────────────────────────┐
│ FCN = 1719                       │       Ncalls = 231 (231 total)       │
│ EDM = 4.59e-05 (Goal: 0.0002)    │               up = 1.0               │
├───────────────┬──────────────────┼──────────────────────────────────────┤
│ Valid Minimum │ Valid Parameters │        No Parameters at limit        │
├───────────────┴──────────────────┼──────────────────────────────────────┤
│ Below EDM threshold (goal x 10)  │           Below call limit           │
├───────────────┬──────────────────┼───────────┬─────────────┬────────────┤
│   Hesse ok    │  Has Covariance  │ Accurate  │  Pos. def.  │ Not forced │
└───────────────┴──────────────────┴───────────┴─────────────┴────────────┘
┌──────────┬───────────────────────┬───────────────────────┬───────────────────────┐
│          │       lambda_s        │         beta          │          amp          │
├──────────┼───────────┬───────────┼───────────┬───────────┼───────────┬───────────┤
│  Error   │  -0.0021  │  0.0021   │   -0.02   │   0.02    │  -0.0011  │  0.0012   │
│  Valid   │   True    │   True    │   True    │   True    │   True    │   True    │
│ At Limit │   False   │   False   │   False   │   False   │   False   │   False   │
│ Max FCN  │   False   │   False   │   False   │   False   │   False   │   False   │
│ New Min  │   False   │   False   │   False   │   False   │   False   │   False   │
└──────────┴───────────┴───────────┴───────────┴───────────┴───────────┴───────────┘
┌───┬──────────┬───────────┬───────────┬────────────┬────────────┬─────────┬─────────┬───────┐
│   │ Name     │   Value   │ Hesse Err │ Minos Err- │ Minos Err+ │ Limit-  │ Limit+  │ Fixed │
├───┼──────────┼───────────┼───────────┼────────────┼────────────┼─────────┼─────────┼───────┤
│ 0 │ lambda_s │  0.0769   │  0.0021   │  -0.0021   │   0.0021   │         │         │       │
│ 1 │ beta     │   0.526   │   0.020   │   -0.020   │   0.020    │         │         │       │
│ 2 │ amp      │  0.1167   │  0.0011   │  -0.0011   │   0.0012   │         │         │       │
└───┴──────────┴───────────┴───────────┴────────────┴────────────┴─────────┴─────────┴───────┘
```
which are the results of calls to the [iminuit package](https://iminuit.readthedocs.io), specifically the calls to `m.migrad`, `m.minos`, and `m.params`. The drawn figure shows the fit overlaid on the data drawn in the last section. 

[[images/Figure_2.png]]

# Shared parameter fitting

We now turn to a more complicated fit, where we shared a parameter across two runs. In this case that parameter is the amplitude. While there is a [global fitter wrapper specific to β-NMR](β), we will use the base class to show its functionality. You may want to refer to the documentation for the [global fitter object](https://github.com/dfujim/bfit/wiki/Global-Fitter). 

```python
import bdata as bd
import numpy as np
import matplotlib.pyplot as plt
from bfit import global_fitter, pulsed_strexp

plt.ion()

# get the data
bdat = [bd.bdata(r, 2020) for r in (40308, 40309)]

# get the time, asymmetry, and errors
dat = np.array([d.asym('c') for d in bdat])
t = dat[:, 0]
a = dat[:, 1]
da = dat[:, 2]

# get pulse length
p_len = [d.get_pulse_s() for d in bdat]

# make fit functions
fn = [pulsed_strexp(bd.life.Li8, p) for p in p_len]

# set up global fitter, sharing the amplitude
gf = global_fitter(fn, t, a, da, shared=(False, False, True))

# do the fit using the trf backend (trf is less sensitive to initial parameters than migrad)
gf.fit(minimizer='trf')

# draw the result
gf.draw('append')

# print results to screen (1/T1, beta, amp)
par, std_l, std_u, cov = gf.get_par()
print(par)

gchi, chi = gf.get_chi()
print(gchi)
```

The printed parameters are

```
[[0.07424127 0.48074714 0.11946754]
 [0.35292229 0.53675213 0.11946754]]
```

with the first sub-array corresponding to the first run loaded. We note that the two sub-arrays share the same third parameter, as required by the set shared parameter. 

The drawn output simply appends each run after each other to quickly check the fit quality: 

[[images/Figure_3.png]]


[bdata]: https://github.com/dfujim/bdata
[minuit]: https://iminuit.readthedocs.io