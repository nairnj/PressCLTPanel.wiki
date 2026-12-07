# Linear Elastic, Decoupled, Discrete Elements (Figure 3)

These calculations simulate pressing a single layer by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use the decoupled analysis.

# Modeling Parameters and Output

The parameters that affect this calculation are `Emean`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, `distribution`, `layerOut`, and `panelOut`. This calculation does not use other parameters, but if deviate from `nlayers=1`, `coupled=0`, and `H=-1`, you will changing to a different model

The output is controlled by values for `layerOut` and `panelOut`
