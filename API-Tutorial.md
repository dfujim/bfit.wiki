The bfit API is designed to provide some basic functionality needed for the specifics of the data collected. These largely include fitting functions for both pulsed and continuous implantation, as well as a few helper functions to aid in sharing parameters and accessing the minuit minimizer. In the following example we will load an SLR run, fit it with a pulsed stretched exponential function. We will then load a second and fit both with shared amplitudes. 

# Fetching data with [bdata](https://github.com/dfujim/bdata)

First we need to get our data loaded into python. This is most easily done with the [bdata](https://github.com/dfujim/bdata) package, which can be done in the following way. 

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