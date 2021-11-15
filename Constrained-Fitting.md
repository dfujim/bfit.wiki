Allows one to constrain the variables by some function, and fit for the parameters of that function which are shared globally. 

## Usage

Write one equation per line which defines a function parameter, using any of the functions in the indicated modules, and/or any of the reserved variable names. For example, 

```
peak = amp*np.sqrt(ENRG/E0)
```

* **Reserved variable names**: Use these variables names (which are reserved) to insert run conditions into the fitting. For example if 1/T<sub>1</sub> was linearly temperature dependent, one could write `1_T1 = a*TEMP+b`. Global parameters "a" and "b" are fitted for, and the function calculates a 1/T<sub>1</sub> for each run based on the linear expression. 

* **Reserved module names**: One has access to all the functions in the list of modules, accessed as `module.function`

* **Reserved function parameter names**: Each constraint equation must define one of these names. The parameter is then appropriately replaced by the entered equation. 

Press "constrain" at the bottom to add the parameters to the main fitting tab and change the fit function appropriately.

# **WARNING**

In version 4.19.2 and later, automatic differentiation from the [jax package](https://jax.readthedocs.io/en/latest/) is used to propagate errors. Prior to this, the error propagation to the constrained parameters is not treated properly. See [issue 111](https://github.com/dfujim/bfit/issues/111) for details. 