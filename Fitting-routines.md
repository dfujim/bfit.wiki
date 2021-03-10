`bfit` allows for users to build their own fitting modules. The module must follow the below template, but otherwise developers may use their plugin to link to any fitting procedure they wish. Note the expected input/output of the `__call__` function.  

Default source code [[here|https://github.com/dfujim/bfit/blob/master/bfit/fitting/default_routines.py]].


# Module Plugin Template

In the following minimal example, all the shown variables and functions _MUST_ be defined and have _EXACTLY_ the same input/output. 

```python
from bfit import pulsed_exp, get_fn_superpos
import pandas as pd
import numpy as np
import bdata as bd

class fitter(object):

    # needed to tell users what routine this is
    __name__ = 'base'
    
    # Define possible fit functions for given run modes
    function_names = {'20': ('Exp', 'Bi Exp', 'Str Exp'), # ...
                     }
     
    # Define names of fit parameters:
    param_names = {'Exp': ('1_T1', 'amp'), # ...
                  }
    
    # nice parameter names for labels - must be one to one unique for later inversion
    pretty_param = {'1_T1': r'$1 / T_1$ (s$^{-1}$)', 
                    'amp':  'Amplitude', # ... 
                   }

    # dictionary of initial parameters
    par_values = {}
    fn_list = {}

    # define list of ok run modes 
    valid_asym_modes = ('c', 'p', # ...
                       )
    
    # probe species spin numbers
    spin = {'Li8': 2,
            # ...
           }

    # ======================================================================= #
    def __init__(self, keyfn, probe_species='Li8'):
        """
            keyfn:          function takes as input bdata or bjoined or bmerged 
                            object, returns string corresponding to unique id of 
                            that object
            probe_species: one of the keys in the bdata.life dictionary.
        """
        
        # example ------------------------------------------------------------
        self.keyfn = keyfn
        self.probe_species = probe_species
        
    # ======================================================================= #
    def __call__(self, fn_name, ncomp, data_list, hist_select, asym_mode, xlims):
        """
            Fitting controller. 
            
            fn_name:    name of function to fit
            ncomp :     number of components to incude (2 = biexp, for example)
            data_list:  list of [[bdata object, pdict, doptions], ]
            
                where pdict = {par:(init val,   # initial guess
                                    bound_lo,   # lower fitting bound
                                    bound_hi,   # upper fitting bound
                                    is_fixed,   # boolean, fix value?
                                    is_shared,  # boolean, share value globally?
                                   )
                              }
                where doptions = {  'omit':str,     # bins to omit in 1F calcs
                                    'rebin':int,    # rebinning factor
                                    'group':int,    # fitting group
                                 }
                                 
            hist_select: string for selection of histograms
            asym_mode:  input for asymmetry calculation type 
                            c: combined helicity
                            h: split helicity
                            p: positive helicity
                            n: negative helicity
                            
                        For 2e mode, prefix with:
                            sl_: combined timebins using slopes
                            dif_: combined timebins using differences
                            raw_: raw time-resolved
                            
                            ex: sl_c or raw_h or dif_c
            xlims: fit subrange of x axis
            
            return tuple( {runid: df}, global chisquared)
                
                where df is data frame with columns
                    res, dres+, dres-, chi
                indexed by parameter name
        """
        
        # example ------------------------------------------------------------
        
        # get function handles
        fns = self.get_fit_fn(fn_name, ncomp, data_list)
        
        # get parameter names
        names = self.gen_param_names(fn_name, ncomp)
        
        # prep output
        output = {}
        
        # iterate over the data and functions
        for data, fn in zip(data_list, fns):
            
            # get asymmetry
            t, a, da = data[0].asym(asym_mode)
            
            # get initial parameters
            p0 = [data[1][k][0] for k in names]
            
            # do the fit
            m = minuit(fn, t, a, da, start=p0)
            m.migrad()
            m.minos()
            
            # make output
            out = pd.DataFrame({'res': np.array(m.values),
                                'dres+': m.mupper,
                                'dres+': m.mlower,
                                'chi': m.chi2},
                                index = names)
            
            output[self.keyfn(data[0])] = out
                
        # calulate global chisquared
        gchi = np.nan
        
        return (output, gchi)
        
    # ======================================================================= #
    def get_fit_fn(self, fn_name, ncomp, data_list):
        """"
            Get the fit functions.
            
            fn_name:    name of function to fit
            ncomp :     number of components to incude (2 = biexp, for example)
            data_list:  list of [[bdata object, pdict, doptions], ]
            
                where pdict = {par:(init val,   # initial guess
                                    bound_lo,   # lower fitting bound
                                    bound_hi,   # upper fitting bound
                                    is_fixed,   # boolean, fix value?
                                    is_shared,  # boolean, share value globally?
                                   )
                              }
                where doptions = {  'omit':str,     # bins to omit in 1F calcs
                                    'rebin':int,    # rebinning factor
                                    'group':int,    # fitting group
                                 }
                                 
                                 
            Return dictionary (keyed by run id: year.run) of function handles
        """
        
        # example ------------------------------------------------------------
        output = {}
        
        for data in data_list:
            
            # get bdata object
            bdat = data[0]
            
            # get the fit function for SLR run
            if bdat.mode == '20':
                
                fn = self.get_fn(fn_name = fn_name, 
                                 ncomp = ncomp, 
                                 pulse_len = bdat.pulse_s, 
                                 lifetime = bd.life[self.pulse_species])
        
                output[self.keyfn(dat)] = fn
        
    # ======================================================================= #
    def gen_param_names(self, fn_name, ncomp):
        """
            Make a list of the parameter names based on the number of components.
            
            fn_name: name of function (should match those in param_names)
            ncomp: number of components
            
            return (names)
        """
        
        # example ------------------------------------------------------------
        
        # get base names: 
        names = list(self.param_names[fn_name])
        
        # expand for number components
        names2 = []
        for i in range(ncomp):
            for n in names:
                names2.append(n+'_'+i)
        
        return names2
        
    # ======================================================================= #
    def gen_init_par(self, fn_name, ncomp, bdataobj, asym_mode='combined'):
        """Generate initial parameters for a given function.
        
            fname: name of function. Should be the same as the param_names keys
            ncomp: number of components
            bdataobj: a bdata object representative of the fitting group. 
            asym_mode: what kind of asymmetry to fit
            
            Set and return pd.DataFrame of initial parameters. 
                col: p0, blo, bhi, fixed
                index: parameter name
        """
        
        # example ------------------------------------------------------------
        
        if fn_name == 'Exp':
            
            # get "estimates"
            par = [1, 1]            # parameter
            blo = [0, 0]            # lower bound
            bhi = [np.inf, np.inf]  # upper bound
            fixed = [False, False]  # default fixed behaviour
            
            # expand based on number of components
            par = par * ncomp
            blo = blo * ncomp
            bhi = bhi * ncomp
            fixed = fixed * ncomp
            
            # make output
            return pd.DataFrame({   'p0': par,
                                    'blo': blo,
                                    'bhi': bhi,
                                    'fixed': fixed}, 
                                index = self.get_param_names())
            
    # ======================================================================= #
    def get_fn(self, fn_name, ncomp=1, pulse_len=-1, lifetime=-1):
        """
            Get the fitting function used.
            
                fn_name: string of the function name users will select. 
                ncomp: number of components, ex if 2, then return exp+exp
                pulse_len: duration of beam on in s
                lifetime: lifetime of probe in s
            
            Returns python function(x, *pars)
        """
        
        # example ------------------------------------------------------------
        
        if fn_name == 'Exp':
            
            # get function
            function = pulsed_exp(lifetime=lifetime, pulse_len=pulse_len)
            
            # expand based on number of components
            return get_fn_superpos([function]*ncomp)
```