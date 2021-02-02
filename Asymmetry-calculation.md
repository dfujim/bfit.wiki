The beta-asymmetry is directly proportional to the nuclear spin polarization of the implanted population. Its calculation is therefore very important for the analysis of the data in these experiments. bfit offers many options for the calculation of asymmetry, each for a different purpose.  

While the calculation for β-NMR and β-NQR is the same, the geometry of the two spectrometers is different, and thus the labelling of the detectors. In the below, we assume the β-NMR spectrometer with forward (F) and backward (B) detectors. In NQR, simply associate "F" with "R" (right) and "B" with "L" (left). In the case where the neutral beam monitors (NBM) are used, the association is F -> NBMF and B -> NBMB.

### Calculation Modes

| Combined | Split | Other |
| :-- | :-- | :-- |
| [Combined Asymmetry](#Combined-Asymmetry) | [Split Helicity]() | [Alpha Diffusion]() |
| [Normalized Combined]() | [Split Counters]() | [Histograms]() |
| [Combined Normalized]() | [Positive/Negative Helicity]() | |
| [Shifted Combined]() | [Shifted Split]() | |
| | [Matched Helicity]() | |
| | [Matched Peak Finding]() | |

---

## Combined Asymmetry

Bfit uses a 4-counter combined asymmetry calculation, in contrast to most other programs which average the two split helicity calculations. The advantage of this method is the elimination of detector rate distortions. 

Let

<img src="https://render.githubusercontent.com/render/math?math=\Large r = \sqrt{\frac{B_%2BF_-}{F_%2BB_-}}">

then, 

<img src="https://render.githubusercontent.com/render/math?math=\Large \mathcal{A} = \frac{r-1}{r%2B1}">


## Split helicity

<img src="https://render.githubusercontent.com/render/math?math=\Large A_{(%2B,-)} = \frac{F_{(%2B,-)}-B_{(%2B,-)}}{F_{(%2B,-)}%2BB_{(%2B,-)}}">

 

## Positive/Negative helicity

Same calculation as the split helicity, but draws only one of the two helicites. 

## Split Counters

<img src="https://render.githubusercontent.com/render/math?math=\Large A = \frac{x_%2B-x_-}{x_%2B%2Bx_-}">

where _x_ is one of _F_, _B_, _L_, or _R_

## Alpha Diffusion (2h only)

The ratio is the number of alpha counts divided by the number of beta counts, regardless of helicity: 

<img src="https://render.githubusercontent.com/render/math?math=\Large \frac{N_\alpha}{N_\beta}">

For example, this would be computed by

<img src="https://render.githubusercontent.com/render/math?math=\Large \frac{(AL0_%2B)+(AL0_%2B)}{(R_%2B)%2B(R_-)%2B(L_%2B)%2B(L_-)}">

## Matched Helicity (20, 2h only)

Normal split helicity, with the (-) helicity mirrored across the mean. Use to check for rate distortion issues.

## Shifted Split (1f, 1n, 1w only)

Draw the difference between the split helicity and the helicity in the first bin. Crudely sets the baseline to zero by subtracting the weighted average of the 5 largest frequency bins. Use to compare spectra in different helicities. 

## Shifted Combined (1f, 1n, 1w only)

Useful for comparing different runs with very different baselines. 

* If a fit exists, subtract the baseline from the fit in the normalization, 
* Otherwise estimate the baseline from the weighted average of the 5 largest frequency bins, and subtract that

## Normalized Combined (1f, 1w only)

Normalize by the baseline value (divide by). 

* If a fit exists, use the baseline from the fit in the normalization, 
* Otherwise estimate the baseline from the weighted average of the 5 largest frequency bins.

## Combined Normalized (20, 2h only)

Normalize by the amplitude (divide by). 

* If a fit exists and has the parameter "amp": divide by the amp
* Otherwise divide by the first value as an approximation of t=0. Note that the first value is affected by the rebinning to account for error in the first few bins, as they are often unreliable.

## Matched Peak Finding (1n only)

Flip the (-) along the mean, find the position of the maximum and indicate it. Useful for setting the Rb cell bias voltage. 

## Histograms

Draw the counts in the histograms, superimposed. Does not label with run number

---

# 20 Mode 

Removes prebeam bins. Time bins are ID'd by their centers, not the leading edge. 

---

# 1F and 1N Scan Combination

Multiscans are considered as a single scan with long integration time. Histogram bins are summed according to their frequency bin, errors are Poisson. Asymmetry is then calculated from the summed histograms. 

---

# Alpha Tagging

Computations are as in the 20 mode, but counters for β in coincidence with α are used separately from counters for β in coincidence with ᾱ (no α present), as well as the usual counters which do not take alpha tagging into consideration. 

---

# 2E Mode 

2E mode measures as a function of frequency over time, so one can either plot the asymmetry as a function of time, or combine the times by some method. For the following, let's say we have times t<sub>-2</sub>, t<sub>-1</sub>, t<sub>0</sub>, t<sub>+1</sub>, t<sub>+2</sub>

## Raw

Asymmetries for each time bin as calculated as normal, for each of the time bins. 

## Difference Combined

Working off of the raw asymmetry calculations we can combine asymmetries by taking the difference at the times t<sub>-1</sub> and t<sub>+1</sub>.

## Slopes Combined

Working off of the raw asymmetry calculations we can combine asymmetries in the following way: 

1. For each frequency bin of times t<sub>-1</sub> and t<sub>-2</sub> as well as t<sub>+1</sub> and t<sub>+2</sub>, find the linear line of best fit. 
2. Project these onto t<sub>0</sub>
3. Take the difference 
