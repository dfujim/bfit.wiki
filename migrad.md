Migrad is the main minimization algorithm provide in the Minuit2 code provided with root. bfit accesses the algoritm through [[iminuit|https://iminuit.readthedocs.io/en/stable/index.html]]. 

bfit provides a custom least squares object to account for errors in both x and y, of which either or both may be asymmetric. This is done in the following way, as is outlined on the [[ROOT website|https://root.cern.ch/doc/master/classTGraph.html#aa978c8ee0162e661eae795f6f3a35589]], and [here](Chi-Squared).

* If the `migrad (hesse)` option is used, then report hesse errors. 
* If the `migrad (minos)` option is used, then report minos errors. In the case where minos errors fail, hesse errors are reported for those values.  
