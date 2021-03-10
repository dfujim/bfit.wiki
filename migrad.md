Migrad is the main minimization algorithm provide in the [MINUIT2](https://root.cern.ch/doc/master/Minuit2Page.html) code provided with [ROOT](https://root.cern.ch/). bfit accesses the algoritm through [[iminuit|https://iminuit.readthedocs.io/en/stable/index.html]]. 

bfit provides a custom [least squares object](Chi-Squared) to account for errors in both x and y, of which either or both may be asymmetric. This is done in the following way, as is outlined on the [[ROOT website|https://root.cern.ch/doc/master/classTGraph.html#aa978c8ee0162e661eae795f6f3a35589]]:

<img src="https://render.githubusercontent.com/render/math?math=\Large \chi^2 = \frac{(y-f(x))^2}{\sigma_y^2 %2B \left[\frac{1}{2}(\sigma_x^{low} %2B \sigma_x^{high})f'(x)\right]^2}">

where 𝜎<sub>y</sub> is the error in y, 𝜎<sub>x</sub> is the error in x, and f'(x) = df/dx is the first derivative of the fit function f.

Asymmetric errors in y are accounted for by using the error on the side of the functions. Thus

* 𝜎<sub>y</sub> = 𝜎<sub>y</sub><sup>low</sup> if f(x)<y
* 𝜎<sub>y</sub> = 𝜎<sub>y</sub><sup>high</sup> if f(x)>y

If the `migrad (hesse)` option is used, then report hesse errors. 
If the `migrad (minos)` option is used, then report minos errors. In the case where minos errors fail, hesse errors are reported for those values.  
