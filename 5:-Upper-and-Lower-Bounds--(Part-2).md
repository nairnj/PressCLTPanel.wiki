# Upper and Lower Bounds Using a Coupled Analysis (Figures 4 and 5)

Upper and lower bounds in the paper were found using a decoupled, infinite element analysis. The results in the paper were derived in Mathematica. Because it needs numerical integration that need numerical integrations, the calculations are slow. The results are in the `MathModeling.nb` notebook file.

The python code can reproduce those calculations or do any other ones. Furthermore, direct coding is much faster than the Mathematica commands (al least using the Mathematica command in `MathModeling.nb`.

## Parameters and Output

The only parameters that affect these calculations are `Emean`, `Estd`, `Zmean`, `Zstd`, `ell`, and `npts`. All other parameters are ignored regardless of their values.

The project code handles setting all these values (except for `npts`, which is number of points in the pressure plots). Enter values requested for each property to get upper and lower bounds.

The output is always two plots --- one for lower and upper bound pressure as a function of deformation and one for lower and upper bound area in contact as a function of pressure.