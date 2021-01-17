```python
def quadlorentzian(freq, nu_0, nu_q, eta, theta, phi, 
                   amp0, amp1, amp2, amp3, 
                   fwhm0, fwhm1, fwhm2, fwhm3, I)
```

Superposition of Lorentzians according to 2nd order perturbation theory quadrupole splitting of the Zeeman interaction [ [[source|https://github.com/dfujim/bfit/blob/master/bfit/fitting/functions.py]] ]

## Arguments
* `freq`: Frequencies at which to evaluate the function. Can be a `float` or an `np.ndarray`
* `nu_0`: Larmor frequency 
* `nu_q`: Quadrupole splitting frequency 
* `eta`: Electric field gradient asymmetry in the range [0, 1]
* `theta`: Azimuthal angle of the principal axis system (β in notation of Euler angles in the paper)
* `phi`: Polar angle of the principal axis system (α in notation of Euler angles in the paper)
* `amp#`: Amplitudes of each of the peaks
* `fwhm#`: Full width at half maximum of each of the peaks
* `I`: Total nuclear spin

The definition of the quadrupole splitting frequency in this formulation is:

<img src="https://render.githubusercontent.com/render/math?math=\Large \nu_q = \frac{3e^2Qq}{4I(2I-1)}">

## Returns

Superimposed Lorentzian equations whose peak values correspond to the locations of a split Zeeman interaction by a quadrupole interaction with an electric field gradient. 

Reference: [P. P. Man, "Quadrupolar Interactions", in Encyclopedia of Magnetic Resonance, edited by R. K. Harris and R. E. Wasylishen](https://doi.org/10.1002/9780470034590.emrstm0429.pub2)
        
## Example
```python
quadlorentzian(np.linspace(1e6,1e6+200,1000), 1e6+100, 10, 1, 0, 0, 1, 1, 1, 1, 2, 2, 2, 2, 2)
```
