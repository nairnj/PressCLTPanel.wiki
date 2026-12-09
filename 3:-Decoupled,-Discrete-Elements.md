# Linear Elastic, Decoupled, Discrete Elements (Figure 3)

These calculations simulate pressing a single layer of linear elastic elements by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use the decoupled analysis.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, and `distribution`. These calculations do not use other parameters, but if you deviate from `nlayers=1`, `coupled=0`, and `H=-1`, you will be changing to a different model. The default code only asks for `elements` and `reps`, which were options discussed in the paper. You can change to other parameters for new calculations or add code to request that parameter from the user. All calculations in the paper used a log-normal distribution in gap spacing (`distribution=0`). An option to use normal distribution of element thickness instead (`distribution=1`) was implemented to confirm it has no noticeable effect for typical CLT parameters and compared to the scatter seen in discrete-element results.

The output is controlled by values for `layerOut` and `panelOut`. The default code asks you to provide `layerOut` only, although `panelOut` can provide differ style of output if needed.
