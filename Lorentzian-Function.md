```python
def lorentzian(freq, peak, fwhm, amp)
```
An inverted Lorentzian function (positive amplitude results in negative output) for fitting β-NMR resonances ([[source|https://github.com/dfujim/bfit/blob/master/bfit/fitting/functions.py]]).

## Arguments
* `freq`: Frequencies at which to evaluate the Lorentzian. Can be a `float` or an [`np.ndarray`]
* `peak`: Location of the peak
* `fwhm`: Full width at the half-maximum
* `amp`: Height of the function (minimum value, given that the function is inverted)

## Returns

Lorentzian equation with the same shape as `freq`, according to the equation

<img src="https://render.githubusercontent.com/render/math?math=\Large L(x, x_0, \Gamma, A) = -A\frac{\left(\frac{1}{2}\Gamma\right)^2}{(x-x_0)^2%2B\left(\frac{1}{2}\Gamma\right)^2}">

See also [wolfram alpha](https://mathworld.wolfram.com/LorentzianFunction.html) for details.

## Example
```python
lorentzian(np.arange(100), 50, 10, 1)
```

[`np.ndarray`]: https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html