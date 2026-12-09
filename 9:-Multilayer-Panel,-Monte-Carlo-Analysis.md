#  Multilayer panel with linear elastic, coupled, discrete elements (Figure 9)

These calculations simulate pressing a multilayer CLT panel. First, it generates $N$ single layer calculations for pressure and area in contact where $N$ is number layers in the panel. Next it applies pressure to those layers treating them a homogenized layers in series with precalculated pressure-deflection response. The final output is pressure as function for deformation for the entire panel and the minimum area in contact between adjacent layers. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use a coupled analysis, which allows it to depend on standard deviation in modulus.

# Parameters and Output

The parameters that affect this calculation are `Emean`, `Estd`, `Zmean`, `Zstd`, `nlayers`, `ell`, `elements`, `reps`, and `distribution`. This calculation does not use other parameters, but if you deviate from `coupled=1`, you will be changing to a different model. The default code only asks for `nlayers`, `elements`, and `reps`. The default settings for other parameters can be changed in code or added as options for user input in this model's block.

The output is controlled by values for `layerOut` and `panelOut`. The default code asks for both these options. For multilayer panel calculation `layerOut` means to output result for individual layers that are precalculated before panel calculations. Typically this option is set to 0 for no output. The `panelOut` option is to get final results for multilayer panel pressing.
