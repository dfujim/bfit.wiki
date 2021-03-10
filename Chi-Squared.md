[[[source|https://github.com/dfujim/bfit/blob/master/bfit/fitting/leastsquares.py]]]

The chi-squared is caluclated to include both errors in x and asymmetric errors, following the procedure outlined by [ROOT](https://root.cern.ch/doc/master/classTGraph.html#aa978c8ee0162e661eae795f6f3a35589):

<img src="https://render.githubusercontent.com/render/math?math=\Large \chi^2 = \sum\frac{[y-f(x)]^2}{\sigma_y^2 %2B [\frac{1}{2}(\sigma_{xlow} %2B \sigma_{xup})f'(x)]^2}"> 

where 

* <img src="https://render.githubusercontent.com/render/math?math=\sigma_y"> is the error in _y_, where <img src="https://render.githubusercontent.com/render/math?math=\sigma_y = \sigma_{ylow}"> if <img src="https://render.githubusercontent.com/render/math?math=f(x) < y"> and <img src="https://render.githubusercontent.com/render/math?math=\sigma_y = \sigma_{yup}"> if <img src="https://render.githubusercontent.com/render/math?math=f(x) > y">
* <img src="https://render.githubusercontent.com/render/math?math=\sigma_{xlow}"> is the lower error in x
* <img src="https://render.githubusercontent.com/render/math?math=\sigma_{xup}"> is the upper error in x

