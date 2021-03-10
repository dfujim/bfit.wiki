Both NMR and NQR have two main thermometer channels: A and B. Both should have the same readback, but they can differ, especially at low temperature. Typically, channel A is used, however this is not always the case. 

There are three options offered by this thermometer channel switch: 

* A
* B 
* (A+B)/2

to use either channel A, channel B or the average of the two as the temperature reading. 

The average is taken without regard to the error, however the error is propagated properly, adding in quadrature. 

When the [cyro-oven] is in place, the default is set to `oven_readC`.

[cryo-oven]: https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0388862