# Linear Hardening, Decoupled, Discrete Elements (Figure 8)

These calculations simulate pressing a single layer by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be nonlinear using a linear hardening law with parameters `H` and `ey`. The calculations use the decoupled analysis.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `H`, `ey`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, and `distribution`. This calculation does not use other parameters, but if you deviate from `nlayers=1` and `coupled=0`, you will be changing to a different model. The default code only asks for `H`, `ey`, `elements`, and `reps`. The default settings for other parameters can be changed in code or added as options for user input in this model's block.

The output is controlled by values for `layerOut` and `panelOut`. The default code asks for `layerOut` option.
