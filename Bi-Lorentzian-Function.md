```python
def bilorentzian(freq, peak, fwhmA, ampA, fwhmB, ampB)
```
The superposition of two inverted Lorentzian functions (positive amplitude results in negative output) for fitting β-NMR resonances with the same peak value [ [[source|https://github.com/dfujim/bfit/blob/2339b69b6dc09a4ba1b70c0165a5dd3a817b6a6a/bfit/fitting/functions.py#L27-L29]] ]

## Arguments
* `freq`: Frequencies at which to evaluate the Lorentzian. Can be a `float` or an `np.ndarray`
* `peak`: Location of the peak
* `fwhmA`: Full width at the half-maximum of one of the Lorentzians
* `ampA`: Height of of one of the Lorentzians
* `fwhmB`: Full width at the half-maximum of the other Lorentzian
* `ampB`: Height of the other Lorentzian

## Returns

Superimposed Lorentzian equations with the same shape as `freq`. Equivalent to `lorentzian(freq, peak, fwhmA, ampA) + lorentzian(freq, peak, fwhmB, ampB)`.

## Example
```python
bilorentzian(np.arange(100), 50, 10, 1, 0.1, 0.5)
```
