The beta-asymmetry is directly proportional to the nuclear spin polarization of the implanted population. Its calculation is therefore very important for the analysis of the data in these experiments. bfit offers many options for the calculation of asymmetry, each for a different purpose.  

While the calculation for β-NMR and β-NQR is the same, the geometry of the two spectrometers is different, and thus the labelling of the detectors. In the below, we assume the β-NMR spectrometer with forward (F) and backward (B) detectors. In NQR, simply associate "F" with "R" (right) and "B" with "L" (left). In the case where the neutral beam monitors (NBM) are used, the association is F -> NBMF and B -> NBMB.

### Calculation Modes

| Combined | Split | Other |
| :-- | :-- | :-- |
| [Combined Asymmetry](#Combined-Asymmetry) | [Split Helicity](#Split-Helicity) | [Alpha Diffusion](#Alpha-Diffusion) |
| [Normalized Combined](#Normalized-Combined) | [Split Counters](#Split-Counters) | [Histograms](#Histograms) |
| [Combined Normalized](#Combined-Normalized) | [Positive/Negative Helicity](#PositiveNegative-Helicity) | |
| [Shifted Combined](#Shifted-Combined) | [Shifted Split](#Shifted-Split) | |
| | [Matched Helicity](#Matched-Helicity) | |
| | [Matched Peak Finding](#Matched-Peak-Finding) | |

---

## Combined Asymmetry

Bfit uses a 4-counter combined asymmetry calculation, in contrast to most other programs which average the two split helicity calculations. The advantage of this method is the elimination of detector rate distortions. 

Let

<img src="https://render.githubusercontent.com/render/math?math=\Large r = \sqrt{\frac{B_%2BF_-}{F_%2BB_-}}">

then, 

<img src="https://render.githubusercontent.com/render/math?math=\Large \mathcal{A} = \frac{r-1}{r%2B1}">


## Split Helicity

The asymmetry based on the forward and backward detectors for a single polarization, or helicity. The asymmetry for each is as follows: 

<img src="https://render.githubusercontent.com/render/math?math=\Large A_{(%2B,-)} = \frac{F_{(%2B,-)}-B_{(%2B,-)}}{F_{(%2B,-)}%2BB_{(%2B,-)}}">

This mode draws both helicities in the same figure at once. 

## Positive/Negative Helicity

Same calculation as the [split helicity](#Split-Helicity), but draws only one of the two helicites. 

## Split Counters

Similar to the [split helicity](#Split-Helicity) calculation, but use only a single counter and form the asymmetry based on the differences after changing the orientation of the initial polarization. Note that this method is extremely sensitive to rate distortion, especially in the case of time-integrated run modes such as 1f. Because the time-resolved modes (i.e., 20) switch the laser helicity much more frequently, the rate poses less (but still significant) issue. 

<img src="https://render.githubusercontent.com/render/math?math=\Large A = \frac{x_%2B-x_-}{x_%2B%2Bx_-}">

where _x_ is one of _F_, _B_, _L_, or _R_

## Alpha Diffusion

For 2h mode only.

The ratio is the number of alpha counts divided by the number of beta counts, regardless of helicity: 

<img src="https://render.githubusercontent.com/render/math?math=\Large \frac{N_\alpha}{N_\beta}">

For example, this would be computed by

<img src="https://render.githubusercontent.com/render/math?math=\Large \frac{(AL0_%2B)+(AL0_%2B)}{(R_%2B)%2B(R_-)%2B(L_%2B)%2B(L_-)}">

## Matched Helicity 

For 20 and 2h modes only. 

Normal [split helicity](#Split-Helicity), with the (-) helicity mirrored across the mean. Useful for checking for rate distortion issues, which are present when the helicities are not symmetric.

## Shifted Split

For modes 1f, 1n, and 1w only.

Draw the difference between the [split helicity](#Split-Helicty) and the helicity in the first bin. Crudely sets the baseline to zero by subtracting the weighted average of the 5 largest frequency bins. Use to compare spectra in different helicities, in the cases where the RF does not fully saturate the line when on resonance. 

## Shifted Combined

For modes 1f, 1n, and 1w only.

Shift the [combined asymmetry](#Combined-Asymmetry) by the baseline value far off-resonance. Useful for comparing different runs with very different baselines. 

* If a fit exists, subtract the baseline from the fit in the normalization, 
* Otherwise estimate the baseline from the weighted average of the 5 largest frequency bins, and subtract that value.

## Normalized Combined

For modes 1f and 1w only.

Normalize the [combined asymmetry](#Combined-Asymmetry) by the baseline value far off-resonance. 

* If a fit exists, use the baseline from the fit in the normalization, 
* Otherwise estimate the baseline from the weighted average of the 5 largest frequency bins.

## Combined Normalized

For modes 20 and 2h only.

Normalize the [combined asymmetry](#Combined-Asymmetry) by the initial asymmetry. 

* If a fit exists and has the parameter "amp": divide by the amp
* Otherwise divide by the first value as an approximation of t=0. Note that the first value is affected by the rebinning to account for error in the first few bins, as they are often unreliable.

## Matched Peak Finding

For 1n mode only.

Flip the (-) helicity along the mean, find the position of the maximum and indicate it. Useful for setting the Rb cell bias voltage. 

## Histograms

Draw the raw counts in the histograms used in the asymmetry calculations. Includes the NBM. Does not label with run number. Use for diagnosing low-level problems. This drawing mode is not well-suited for stacking runs. 

