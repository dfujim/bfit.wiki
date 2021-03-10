```python
def bilorentzian(freq, peak, fwhmA, ampA, fwhmB, ampB)
```
The superposition of two inverted [Lorentzian] functions (positive amplitude results in negative output) for fitting β-NMR resonances with the same peak value ([[source|https://github.com/dfujim/bfit/blob/master/bfit/fitting/functions.py]]).

## Arguments
* `freq`: Frequencies at which to evaluate the [Lorentzian]. Can be a `float` or an [`np.ndarray`]
* `peak`: Location of the peak
* `fwhmA`: Full width at the half-maximum of one of the [Lorentzians]
* `ampA`: Height of of one of the [Lorentzians]
* `fwhmB`: Full width at the half-maximum of the other [Lorentzian]
* `ampB`: Height of the other [Lorentzian]

## Returns

Superimposed [Lorentzian] equations with the same shape as `freq`. Equivalent to `lorentzian(freq, peak, fwhmA, ampA) + lorentzian(freq, peak, fwhmB, ampB)`.

## Example
```python
bilorentzian(np.arange(100), 50, 10, 1, 0.1, 0.5)
```

[Lorentzian]: Lorentzian-Function
[`np.ndarray`]: https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html