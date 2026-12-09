# Upper and Lower Bounds Using a Coupled Analysis (Figure 4)

Figure 4 plots preliminary information for finding upper and lower bound plots in Figure 5. Figure 4A in the paper has example plots for modulus distribution as a function of gap spacing needed to derive upper and lower bounds. These plot are straight-forward plots of functions. Figure 4B has plots for upper bound and lower bound modified cumulative distribution functions --- $`\Phi_{UB}^*`$ and $`\Phi_{UB}^*`$. These need simple numerical integrations. The paper generated these plots using Mathematica --- see the `MathModeling.nb` notebook file for details. This code implements those same calculations to allow generating plots for a different set of parameters.,

## Parameters and Output

The only parameters that affect these calculations are `Emean`, `Estd`, `Zmean`, `Zstd`, and `npts`. All other parameters are ignored regardless of their values. The default code asks for all these values (except for `npts`, which is number of points used in plots). Enter values requested for each property to get the results.

The output is always two plots --- one for distribution of modulus as function of gap spacing for coupled model to generate upper and lower bounds and one for cumulative distribution functions --- $`\Phi_{UB}^*`$ and $`\Phi_{UB}^*`$. Both plots include corresponding terms for a decoupled mode (where modulus is just $E_{mean}$ and $\Phi$ is just cumulative distribution function for the gap spacing).