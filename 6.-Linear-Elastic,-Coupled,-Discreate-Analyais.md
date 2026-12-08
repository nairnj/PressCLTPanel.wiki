# Linear Elastic, Coupled, Discrete Elements (Figure 6)

These calculations simulate pressing a single layer by generating both random gap and modulus for each element using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use the coupled analysis.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `Estd`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, `distribution`, `layerOut`, and `panelOut`. This calculation does not use other parameters, but if deviate from `nlayers=1`, `coupled=1`, and `H=-1`, you will be changing to a different model

The output is controlled by values for `layerOut` and `panelOut`. Note that in a coupled model, the modified cumulative distribution function ($$\Phi^*$$) differs from the area fraction in contact. Layer results for area therefore includes both $$\Phi^*$$ and area fraction in contact.
