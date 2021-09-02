The needed corrections vary according to which asymmetry calculation is requested. To retain the logic of scan combinations (summing over the raw counters prior to asymmetry calculation), the goal in all cases is to modify the raw counts such that the resulting asymmetry has a flat baseline. 

## Split Helicity and Counter Asymmetry Corrections

Regardless of the run mode, for simplicity assume we are working with the variables `F` and `B`. 

* In split helicity calculations these may refer to either the `+` or `-` helicity states. 
* In split counter modes `F` will refer to the `+` helicity state and `B` will refer to the `-` helicity state of a single counter
* For NQR runs, let `F = R` and `B = L`

First we fit the baseline of the asymmetry of each of the individuals scans

<img src="https://render.githubusercontent.com/render/math?math=\Large A_i = \frac{F_i-B_i}{F_i%2BB_i}">

with the function `f(x) = a*x+b`. Then, we can find the new asymmetry as: 

<img src="https://render.githubusercontent.com/render/math?math=\Large A^'_i = A_i %2B a_i (\bar{x} - x)">

where `x` is the independent variable (in most cases this will be the frequency). We can then modify the `F` counts as follows to correct the baseline in each scan:

<img src="https://render.githubusercontent.com/render/math?math=\Large F^'_i = \frac{1%2B\gamma_i}{1-\gamma_i}B_i"> 

where

<img src="https://render.githubusercontent.com/render/math?math=\Large \gamma_i = A_i %2B a_i(\bar{x} - x)">. 

Scan combination then proceeds as usual, first summing over the (now corrected) histogram counts for each unique frequency and constructing the appropriate asymmetry. Errors are also calculated as before, as Poissonian. 

## 4-Counter Combined Asymmetry Corrections

In this case, we are interested in the asymmetry

<img src="https://render.githubusercontent.com/render/math?math=\Large A = \frac{r-1}{r%2B1}">

where

<img src="https://render.githubusercontent.com/render/math?math=\Large r = \sqrt{\left(\frac{B_%2B}{F_%2B}\right)\left(\frac{F_-}{B_-}\right)}">

and since the two helicity states are acquired at different times, the quantities we are interested in flattening are the two ratios <img src="https://render.githubusercontent.com/render/math?math=\frac{B_%2B}{F_%2B}">
 and <img src="https://render.githubusercontent.com/render/math?math=\frac{F_-}{B_-}">. We arbitrarily choose the numerators to modify (avoiding any potential divide by zero errors), such that:

- <img src="https://render.githubusercontent.com/render/math?math=\Large B^'_%2B = F_%2B(r %2B a_%2B(\bar{x}-x))">
- <img src="https://render.githubusercontent.com/render/math?math=\Large F^'_- = B_-(r %2B a_-(\bar{x}-x))">

Where as before `a` is the baseline slope of each of the two helicity states. As with the prior section, scans are combined as they would normally, although now using the corrected histograms. 

## Over-Corrections

In some cases it was found that the baseline corrections didn't quite leave the scan-combined asymmetry fully corrected. In these cases a global coefficeint `f` was applied to the slopes of each of the scans to ensure that the resulting scan-combined was flattened. This appears to be more important in the case of the split helicity and counter asymmetries than the 4-counter method. 