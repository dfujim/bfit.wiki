The beta-asymmetry is directly proportional to the nuclear spin polarization of the implanted population. Its calculation is therefore very important for the analysis of the data in these experiments. bfit offers many options for the calculation of asymmetry, each for a different purpose.  

While the calculation for β-NMR and β-NQR is the same, the geometry of the two spectrometers is different, and thus the labelling of the detectors. In the below, we assume the β-NMR spectrometer with forward (`F`) and backward (`B`) detectors. In NQR, simply associate `F` with `R` (right) and `B` with `L` (left). In the case where the neutral beam monitors (NBM) are used, the association is `F` -> `NBMF` and `B` -> `NBMB`.

### Calculation Modes

| Combined | Split | Other |
| :-- | :-- | :-- |
| [Combined Asymmetry] | [Split Helicity] | [Alpha Diffusion] |
| [Normalized Combined] | [Split Counters] | [Histograms] |
| [Combined Normalized] | [Positive/Negative Helicity] | |
| [Shifted Combined] | [Shifted Split] | |
| | [Matched Helicity] | |
| | [Matched Peak Finding] | |

### Pulsed beam mode

In this case, bfit automatically removes the prebeam histogram bins as indicated by the PPG parameters stored in the run header. The only exception are a few NQR runs where the PPG parameters contain an off-by-one error. In this case, a warning is printed that the behaviour has changed and a threshold is applied to find the prebeam bins. The prebeam bins may be viewed by drawing the raw [Histograms].

From pulsed beam mode one can also estimate the [deadtime] of the rate counters. 

Daughter activity corrections are needed and implemented for [<sup>31</sup>Mg]. 

Background estimation is accomplished by averaging the prebeam bins and subtracting the result from all bins. 

### Combining scans

In time-integrated run modes, many scans are taken and are saved as a function of time. These multi-scan runs are considered to be a single scan with long integration time. Histogram bins are summed according to their frequency bin, and the errors are calculated according to a Poisson distribution. The asymmetry is then calculated from the summed histograms. 

This scan combination strategy is employed even in the case of [baseline corrections].

### Alpha-tagged modes

In 2h mode, betas may be selected which are in coincidence with an alpha or not. Computations are otherwise as in other time-resolved modes.

### 2e mode

This mode measures as a function of frequency and time, so one can either plot the asymmetry as a function of time, or combine the times by some method. For the following, let's say we have times t<sub>-2</sub>, t<sub>-1</sub>, t<sub>0</sub>, t<sub>+1</sub>, t<sub>+2</sub>.

| 2e mode draw types |
| :-- |
| [Raw] |
| [Difference Combined] |
| [Slopes Combined] |

[<sup>31</sup>Mg]: https://github.com/dfujim/bfit/wiki/Activity-corrections-for-31Mg
[Alpha Diffusion]: https://github.com/dfujim/bfit/wiki/Alpha-Diffusion
[Combined Asymmetry]: https://github.com/dfujim/bfit/wiki/Combined-Asymmetry
[Combined Normalized]: https://github.com/dfujim/bfit/wiki/Combined-Normalized
[deadtime]: https://github.com/dfujim/bfit/wiki/Deadtime
[Difference Combined]: https://github.com/dfujim/bfit/wiki/Difference-Combined
[Histograms]: https://github.com/dfujim/bfit/wiki/Raw-Histograms
[Matched Helicity]: https://github.com/dfujim/bfit/wiki/Matched-Helicity
[Matched Peak Finding]: https://github.com/dfujim/bfit/wiki/Matched-Peak-Finding
[Normalized Combined]: https://github.com/dfujim/bfit/wiki/Normalized-Combined
[Positive/Negative Helicity]: https://github.com/dfujim/bfit/wiki/Positive-Negative-Helicity
[Raw]: https://github.com/dfujim/bfit/wiki/Raw
[Shifted Combined]: https://github.com/dfujim/bfit/wiki/Shifted-Combined
[Shifted Split]: https://github.com/dfujim/bfit/wiki/Shifted-Split
[Slopes Combined]: https://github.com/dfujim/bfit/wiki/Slopes-Combined
[Split Counters]: https://github.com/dfujim/bfit/wiki/Split-Counters
[Split Helicity]: https://github.com/dfujim/bfit/wiki/Split-Helicity
[baseline corrections]: https://github.com/dfujim/bfit/wiki/Scan-Baseline-Corrections