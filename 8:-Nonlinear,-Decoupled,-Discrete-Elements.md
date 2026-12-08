# Linear Hardening, Decoupled, Discrete Elements (Figure 3)

These calculations simulate pressing a single layer by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be nonlinear using linear hardening law. The calculations use the decoupled analysis.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `H`, `ey`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, and `distribution`. This calculation does not use other parameters, but if you deviate from `nlayers=1` and `coupled=0`, you will changing to a different model

The output is controlled by values for `layerOut` and `panelOut`.
