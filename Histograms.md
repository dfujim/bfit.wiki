Allow setting of histograms for the calculation of asymmetries. Passed directly to [[bdata.bdata.asym|https://github.com/dfujim/bdata/blob/master/bdata/bdata.py]] function as the `hist_select` option. 

String to specify which histograms get combined into making the asymmetry calculation. Deliminate with ``,`` or ``;``. Histogram names cannot  therefore contain either of these characters.

Input format: 

```
SideA_HelicityA, SideA_HelicityB, SideB_HelicityA, SideB_HelicityB
```

Where the resulting calculation is, for example:  

```
Asymmetry_HelicityA = (SideA_HelicityA - SideB_HelicityA) / (SideA_HelicityA + SideB_HelicityA)
```

Options for `SideA` and `SideB` are 

| Experiment | Counter Label |
| :-- |  :-- |
| β-NMR | `F`, `B` |
| β-NQR (standard) | `L`, `R` |
| β-NQR (alpha-tagged) | `L`, `R`, `TR`, `TL`, `nTR`, `nTL` |

where 

| Counter Label | Description |
| :-- |  :-- |
| `F` | Forward |
| `B` | Backward |
| `L` | Left |
| `R` | Right |
| `TR` | α-tagged Right |
| `TL` | α-tagged Left |
| `TR` | α-tagged Right |
| `nTL` | ᾱ-tagged Left |
| `nTR` | ᾱ-tagged Right |

Do not include spaces in your list. Example: 

```
F+,F-,B+,B-
```