```python
def gaussian(freq, mean, sigma, amp)
```

Your standard Gaussian function, inverted for ease of fitting β-NMR resonances ([[source|https://github.com/dfujim/bfit/blob/master/bfit/fitting/functions.py]]).

## Arguments
* `freq`: Frequencies at which to evaluate the function. Can be a `float` or an `np.ndarray`
* `mean`: Location of the peak, coincident with the average
* `sigma`: Standard deviation of the distribution
* `amp`: Height of the function (minimum value, given that the function is inverted)

## Returns

Gaussian function according to 

<img src="https://render.githubusercontent.com/render/math?math=\Large G(x, \mu, \sigma, A) = -A \cdot \exp\left(-\frac{1}{2}\frac{(x-\mu)^2}{\sigma^2}\right)">

See also [wolfram alpha](https://mathworld.wolfram.com/GaussianFunction.html) for details.

## Example
```python
gaussian(np.arange(100), 50, 10, 1)
```
