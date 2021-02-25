<!-- Authored by Ryan M. L. McFadden -->

For β-NMR probes that require multiple decay steps to achieve stability,
a time-dependent correction factor must be introduced in order to accurately
extract the spin-lattice relaxation (SLR) time
(<img src="https://render.githubusercontent.com/render/math?math=T_{1}">).

The exact form of the correction is probe specific and depends on the kinetic
details of the decay series. Of particular importance are all decay progeny that
are β-emitters, which will introduce a time-dependent "background" contribution
to the detected decay events. If the decays have very different <i>Q</i> values
from the probe's, then it may be possible to discriminate between them; however,
this isn't always possible.

Pragmatically, at long times after implantation, the activity from the implanted
β-NMR will dwindle, usually more quickly than the <i>total</i> activity from
all decaying species (i.e., its <i>fractional</i> activity decreases with time).
This results in an apparent attenuation to the observed β-decay asymmetry.
Even in the absence of <i>any</i> SLR, this can result in a time-series where
the asymmetry is damped non-exponentially.

One can derive the correction factor by writing down and solving the rate
equations for the probe's entire decay series. Following this, one can construct
the "experimental" β-NMR asymmetry for two detectors in the usual way,
postulating a background rate which is both time-dependent and large.
More explicit details on the procedure and formulas can be found elsewhere:

- R. M. L. McFadden, A. Chatzichristos, M. H. Dehn, D. Fujimoto, H. Funakubo,
  A. Gottberg, T. Hitosugi, V. L. Karner, R. F. Kiefl, M. Kurokawa, J. Lassen,
  C. D. P. Levy, R. Li, G. D. Morris, M. R. Pearson, S. Shiraki, M. Stachura,
  J. Sugiyama, D. M. Szunyogh, and W. A. MacFarlane.
  <i>On the use of <sup>31</sup>Mg for β-detected NMR studies of solids</i>.
  <a href="https://doi.org/10.7566/JPSCP.21.011047">
  JPS Conf. Proc. <b>21</b>, 011047 (2018).
  </a>

Currently, decay corrections have only been implemented for <sup>31</sup>Mg.
Analytic solutions to the rate equations describing its entire decay series are
available in the bfit API, accessible through:

```python
from bfit.fitting import decay_31mg
```

Specifically, the attenuation factor of interest (i.e., the probe's fractional
activity) is:

```python
decay_31mg.fa_31Mg(time, beam_pulse)
```

which only requires a series of time points and the length of the beam pulse.
Note that there is also an optional argument for the <sup>31</sup>Mg beam rate;
however, using it is unnecessary, as the result is independent of its value
(due to the "normalization" from the total activity).

For those interested in decay corrections for other β-NMR probes,
have a look at the implementation details and notes found in `decay_31mg.py`.
An excellent resource for finding properties of radioisotopes is [LiveChart],
which is maintained by the [IAEA]'s [NDS].

[LiveChart]: https://www-nds.iaea.org/relnsd/vcharthtml/VChartHTML.html
[IAEA]: https://www.iaea.org/
[NDS]: https://www-nds.iaea.org/
