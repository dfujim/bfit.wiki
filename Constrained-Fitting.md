Allows one to constrain the variables by some function, and fit for the parameters of that function which are shared globally. 

## Usage

Write one equation per line which defines a function parameter, using any of the functions in the indicated modules, and/or any of the reserved variable names. For example, 

```
peak = amp*np.sqrt(ENRG/E0)
```

* **Reserved variable names**: Use these variables names (which are reserved) to insert run conditions into the fitting. For example if 1/T<sub>1</sub> was linearly temperature dependent, one could write `1_T1 = a*TEMP+b`. Global parameters "a" and "b" are fitted for, and the function calculates a 1/T<sub>1</sub> for each run based on the linear expression. 

* **Reserved module names**: One has access to all the functions in the list of modules, accessed as `module.function`

* **Reserved function parameter names**: Each constraint equation must define one of these names. The parameter is then appropriately replaced by the entered equation. 

Press fit at the bottom to run the fit. The fitting routine used is that which is selected in the main bfit window, for example [curve_fit](https://github.com/dfujim/bfit/wiki/curve_fit-(trf)) or [migrad](https://github.com/dfujim/bfit/wiki/migrad).

## Output

The global parameters defined in the constraints have their results shown in the popup window. 

The corresponding parameters in the main window are calculated for each run and copied into the main [bfit fitting tab](https://github.com/dfujim/bfit/wiki/Fit-Tab), as are the [Chi-Squared](Chi-Squared) and the global [Chi-Squared](Chi-Squared). The errors of the calculated parameters are found as in the following example 

```
error(parameter) = abs( f(a, b) - f(a+a_error, b+b_error) )
```

where `parameter = f(a, b)`, and `parameter` is the variable in question (e.g., `1_T1`), `f` is the function defining that parameter (e.g, `f(a, b) = a*b`) and the variables `a` and `b` are the new globally shared parameters defined for the constrained fit. 

These are then exportable into a csv file, or drawn, or modelled, in the usual way.