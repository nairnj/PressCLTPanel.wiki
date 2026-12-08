# Linear Elastic, Decoupled, Infinite Elements (Figure 2)

This calculation does numerical integration of a log-normal distribution function to find pressure and area in contact for a layer with infinite number of linear elastic elements. It uses the decoupled analysis. The plots in the paper were calculated symbolically in Mathematica and method can be seen the `MathModeling.nb` notebook file. To allow calculations with different parameters (without needing Mathematica), the python code reproduces the Mathematica calculations. While Mathematica could generate all results in a single command, the python code gives one result for one set of input parameters.

## Parameters and Output

The only parameters that affect this calculation are `Emean`, `Estd`, `Zmean`, `Zstd`, `ell`, and `npts`. All other parameters are ignored regardless of their values.

The output is always two plots --- one for pressure as a function of deformation and one for area in contact as a function of pressure. In this model, the area in contact is equal to the cumulative distribution function.