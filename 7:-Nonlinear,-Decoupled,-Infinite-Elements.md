# Linear Hardening Elements, Decoupled, Infinite Elements (Figure 7)

This calculation does numerical integration of a log-normal distribution function scaled by slope of non-linear function to find pressure and area in contact for a layer with infinite number of linear hardening elements. It uses the decoupled analysis. The plots in the paper were calculated symbolically in Mathematica and method can be seen the `MathModeling.nb` notebook file. To allow calculations with different parameters (without needing Mathematica), the python code reproduces the Mathematica calculations.

## Parameters and Output

The only parameters that affect this calculation are `Emean`, `H`, `ey`, `Zmean`, `Zstd`, `ell`, and `npts`. All other parameters are ignored regardless of their values. The default code asks for all parameters except for `npts`.

The output is always two plots --- one for pressure as a function of deformation and one for area in contact as a function of pressure. The variable `npts` determined number of points for the plots. It uses the default setting.