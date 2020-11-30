`bfit` allows for users to build their own fitting modules. The module must follow the below template, but otherwise developers may use their plugin to link to any fitting procedure they wish. Note the expected input/output of the `__call__` function.  

Default source code [[here|https://github.com/dfujim/bfit/blob/master/bfit/fitting/default_routines.py]].


# Module Plugin Template

In the following minimal example, all the shown variables and functions "MUST" be defined and have "EXACTLY" the same input/output. 

```python
class fitter(object):

    # needed to tell users what routine this is
    __name__ = 'default'
    
    # Define possible fit functions for given run modes:
    function_names = {  '20' : ('Exp',)}
     
    # Define names of fit parameters:
    param_names = {     'Exp'       :('1/T1', 'amp')}

    # define list of ok run modes
    # to get a complete list of the possible modes, run "print(bfit.asym_dict)" in the Run Commands window.  
    valid_asym_modes = ('c', 'p', 'n',)

    # ======================================================================= #
    def __init__(self, probe_species='8Li'):        
        self.probe_species = probe_species  # one of the keys in the bdata.life dictionary.
        
    # ======================================================================= #
    def __call__(self, fn_name, ncomp, data_list, hist_select, xlims):
        """
            Fitting controller. 
            
            fn_name: name of function to fit
            ncomp : number of components to incude (2 = biexp, for example)
            data_list: list of [[bdata object, pdict, doptions],]
            
                where pdict = {par:(init val,   # initial guess
                                    bound_lo,   # lower fitting bound
                                    bound_hi,   # upper fitting bound
                                    is_fixed,   # boolean, fix value?
                                    is_shared,  # boolean, share value globally?
                                   )
                              }
                where doptions = {  'omit' : str,     # bins to omit in 1F calcs
                                    'rebin' : int,    # rebinning factor
                                    'group' : int,    # fitting group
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
            returns ({run: [[par_names], [par_values], [par_errors],
                                         [chisquared], [fitfunction pointers]]},
                         global chisquared) # tuple
        """
        # do stuff

        return (output_dict,gchi)

    # ======================================================================= #
    def gen_param_names(self, fn_name, ncomp):
        """
            Make a list of the parameter names based on the number of components.
            
            fn_name: name of function (should match those in param_names)
            ncomp:   number of components
            
            return (names) # tuple
        """
        # do stuff

        return tuple(names)
        
    # ======================================================================= #
    def gen_init_par(self, fn_name, ncomp, bdataobj, asym_mode='combined'):
        """
            Generate initial parameters for a given function.
        
            fname:     name of function. Should be the same as the param_names keys
            ncomp:     number of components
            bdataobj:  a bdata object representative of the fitting group. 
            asym_mode: what kind of asymmetry to fit
            
            Set and return dictionary of initial parameters. 
                {par_name:par_value}
        """
        # do stuff

        return init_params_dict
        
    # ======================================================================= #
    def get_fn(self, fn_name, ncomp=1, pulse_len=-1, lifetime=-1):
        """
            Get the fitting function used.
            
                fn_name:    string of the function name users will select. 
                ncomp:      number of components, ex if 2, then return exp+exp
                pulse_len:  duration of beam on in s
                lifetime:   lifetime of probe in s
            
            Returns python function(x, *pars)
        """
        # do stuff        

        return fn
 ```