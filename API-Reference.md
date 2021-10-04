While there are many functions and objects necessary for the GUI to run, we detail here those which have been written with the intent of being used as a part of the public API. 

# Brief Summary

### Functions
* [`bfit.pulsed_exp`](Pulsed-Exponential-Function)
* [`bfit.pulsed_biexp`](Pulsed-Bi-Exponential-Function)
* [`bfit.pulsed_strexp`](Pulsed-Streched-Exponential-Function)
* [`bfit.lorentzian`](Lorentzian-Function)
* [`bfit.bilorentzian`](Bi-Lorentzian-Function)
* [`bfit.quadlorentzian`](Quad-Lorentzian-Function)
* [`bfit.gaussian`](Gaussian-Function)
    
### Curve Fitting
* [`bfit.minuit`](Minuit)
* [`bfit.global_fitter`](Global-Fitter)
* [`bfit.global_bdata_fitter`](Global-Fitter-for-β-NMR)
* [`bfit.fit_bdata`](Fit-bdata)

# Detailed Summary

| Function / Constructor | Description |
| :-- | :-- |
| [`pulsed_exp`](Pulsed-Exponential-Function) | Exponential convoluted with square beam pulse |
| [`pulsed_biexp`](Pulsed-Bi-Exponential-Function) | Superposition of two pulsed exponentials |
| [`pulsed_strexp`](Pulsed-Streched-Exponential-Function) | Stretched exponential convoluted with square beam pulse |
| [`lorentzian(freq, peak, fwhm, amp)`](Lorentzian-Function) | Lorentzian function with height set by `amp` |
| [`bilorentzian(freq, peak, fwhmA, ampA, fwhmB, ampB)`](Bi-Lorentzian-Function) | Superposition of two Lorentzian functions, with equal peak location |
| [`quadlorentzian(freq, nu_0, nu_q, eta, theta, phi, amp0, amp1, amp2, amp3, fwhm0, fwhm1, fwhm2, fwhm3, I)`](Quad-Lorentzian-Function) | Superposition of four Lorentzians according to 2nd order perturbation theory quadrupole splitting |
| [`gaussian(freq, mean, sigma, amp)`](Gaussian-Function) | Gaussian function with height set by `amp` |
      
### Curve Fitting 

| Funciton / Constructor | Description |
| :-- | :-- |
|[`minuit(fn, x, y, dy=None, dx=None, dy_low=None, dx_low=None, fn_prime=None, fn_prime_dx=1e-6, name=None, start=None, error=None, limit=None, fix=None, print_level=1, **kwargs)`](Minuit) | iminuit wrapper with pre-defined least squares equations for ease of use |
|[`global_fitter(fn, x, y, dy=None, dx=None, dy_low=None, dx_low=None, shared=None, fixed=None, metadata=None, fprime_dx=1e-6)`](Global-Fitter) | Chi-squared minimization with parameters shared across multiple data sets |
|[`global_bdata_fitter(data, fn, xlims=None, rebin=1, asym_mode='c', **kwargs)`](Global-Fitter-for-β-NMR) | Same as [`global_fitter`](Global-Fitter) but with β-NMR specific input |
|[`fit_bdata(data, fn, omit=None, rebin=None, shared=None, hist_select='', xlims=None, asym_mode='c', fixed=None, minimizer='migrad+minos', **kwargs)`](Fit-bdata) | β-NMR fitting backend for GUI |