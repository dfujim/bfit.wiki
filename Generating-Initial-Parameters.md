Function for generating the initial parameters seen in the fit tab ([source](https://github.com/dfujim/bfit/blob/master/bfit/fitting/gen_init_par.py)).

```python
def gen_init_par(fn_name, ncomp, bdataobj, asym_mode='combined')
```

## Arguments

* `fn_name`: string, name of function. Options: [`Exp`], [`Bi Exp`], [`Str Exp`], [`Lorentzian`], [`BiLorenzian`], [`Gaussian`], [`QuadLorentz`]
* `ncomp`: int, number of terms to sum together
* `bdataobj`: [bdata object](https://github.com/dfujim/bdata/wiki/bdata)
* `asym_mode`: asymmetry mode. Default: `combined`

## Returns

Dataframe indexed by parameter name, with columns `p0`, `blo`, `bhi` (bounds), and `Fixed`

## Example

```python
In [1]: from bfit import gen_init_par                                                                                               
In [2]: from bdata import bdata                                                                                                     
In [3]: data = bdata(40033, 2020)                                                                                                   
In [4]: gen_init_par('lorentzian', 2, data)                                                                                         
Out[4]: 
                p0  blo      bhi  fixed
peak_0     13000.0  0.0  30000.0  False
fwhm_0     17000.0    0      inf  False
height_0  0.007367    0      inf  False
baseline  0.088881 -inf      inf  False
peak_1     13000.0  0.0  30000.0  False
fwhm_1     17000.0    0      inf  False
height_1  0.007367    0      inf  False

```



[`Exp`]: https://github.com/dfujim/bfit/wiki/Pulsed-Exponential-Function
[`Bi Exp`]: https://github.com/dfujim/bfit/wiki/Pulsed-Bi-Exponential-Function
[`Str Exp`]: https://github.com/dfujim/bfit/wiki/Pulsed-Streched-Exponential-Function
[`Lorentzian`]: https://github.com/dfujim/bfit/wiki/Lorentzian-Function
[`BiLorenzian`]: https://github.com/dfujim/bfit/wiki/Bi-Lorentzian-Function
[`Gaussian`]: https://github.com/dfujim/bfit/wiki/Gaussian-Function
[`QuadLorentz`]: https://github.com/dfujim/bfit/wiki/Quad-Lorentzian-Function