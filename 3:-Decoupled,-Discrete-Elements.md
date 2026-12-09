# Linear Elastic, Decoupled, Discrete Elements (Figure 3)

These calculations simulate pressing a single layer linear elastic elements by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use the decoupled analysis.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, and `distribution`. These calculations do not use other parameters, but if you deviate from `nlayers=1`, `coupled=0`, and `H=-1`, you will be changing to a different model

The output is controlled by values for `layerOut` and `panelOut`.
