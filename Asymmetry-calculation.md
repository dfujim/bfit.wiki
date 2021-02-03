The beta-asymmetry is directly proportional to the nuclear spin polarization of the implanted population. Its calculation is therefore very important for the analysis of the data in these experiments. bfit offers many options for the calculation of asymmetry, each for a different purpose.  

While the calculation for β-NMR and β-NQR is the same, the geometry of the two spectrometers is different, and thus the labelling of the detectors. In the below, we assume the β-NMR spectrometer with forward (F) and backward (B) detectors. In NQR, simply associate "F" with "R" (right) and "B" with "L" (left). In the case where the neutral beam monitors (NBM) are used, the association is F -> NBMF and B -> NBMB.

### Calculation Modes

| Combined | Split | Other |
| :-- | :-- | :-- |
| [Combined Asymmetry](https://github.com/dfujim/bfit/wiki/Combined-Asymmetry) | [Split Helicity](https://github.com/dfujim/bfit/wiki/Combined-Asymmetry) | [Alpha Diffusion](https://github.com/dfujim/bfit/wiki/Alpha-Diffusion) |
| [Normalized Combined](https://github.com/dfujim/bfit/wiki/Normalized-Combined) | [Split Counters](https://github.com/dfujim/bfit/wiki/Split-Counters) | [Histograms](https://github.com/dfujim/bfit/wiki/Raw-Histograms) |
| [Combined Normalized](https://github.com/dfujim/bfit/wiki/Combined-Normalized) | [Positive/Negative Helicity](https://github.com/dfujim/bfit/wiki/Positive-Negative-Helicity) | |
| [Shifted Combined](https://github.com/dfujim/bfit/wiki/Shifted-Combined) | [Shifted Split](https://github.com/dfujim/bfit/wiki/Shifted-Split) | |
| | [Matched Helicity](https://github.com/dfujim/bfit/wiki/Matched-Helicity) | |
| | [Matched Peak Finding](https://github.com/dfujim/bfit/wiki/Matched-Peak-Finding) | |

### Pulsed beam mode

In this case, bfit automatically removes the prebeam histogram bins as indicated by the PPG parameters stored in the run header. The only exception are a few NQR runs where the PPG parameters contain an off-by-one error. In this case, a warning is printed that the behaviour has changed and a threshold is applied to find the prebeam bins. The prebeam bins may be viewed by drawing the [raw histograms](https://github.com/dfujim/bfit/wiki/Raw-Histograms).

### Combining scans

In time-integrated run modes, many scans are taken and are saved as a function of time. These multi-scan runs are considered to be a single scan with long integration time. Histogram bins are summed according to their frequency bin, and the errors are calculated according to a Poisson distribution. The asymmetry is then calculated from the summed histograms. 

### Alpha-tagged modes

In 2h mode, betas may be selected which are in coincidence with an alpha or not. Computations are otherwise as in other time-resolved modes.

### 2e mode

This mode measures as a function of frequency and time, so one can either plot the asymmetry as a function of time, or combine the times by some method. For the following, let's say we have times t<sub>-2</sub>, t<sub>-1</sub>, t<sub>0</sub>, t<sub>+1</sub>, t<sub>+2</sub>.

| 2e mode draw types |
| :-- |
| [Raw](https://github.com/dfujim/bfit/wiki/Raw) |
| [Difference Combined](https://github.com/dfujim/bfit/wiki/Difference-Combined) |
| [Slopes Combined](https://github.com/dfujim/bfit/wiki/Slopes-Combined) |

---

## Split Counters

Similar to the [split helicity](https://github.com/dfujim/bfit/wiki/Split-Helicity) calculation, but use only a single counter and form the asymmetry based on the differences after changing the orientation of the initial polarization. Note that this method is extremely sensitive to rate distortion, especially in the case of time-integrated run modes such as 1f. Because the time-resolved modes (i.e., 20) switch the laser helicity much more frequently, the rate poses less (but still significant) issue. 

<img src="https://render.githubusercontent.com/render/math?math=\Large A = \frac{x_%2B-x_-}{x_%2B%2Bx_-}">

where _x_ is one of _F_, _B_, _L_, or _R_
