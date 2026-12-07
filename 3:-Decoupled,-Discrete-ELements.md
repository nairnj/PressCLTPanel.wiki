# Linear Elastic, Decoupled, Discrete Elements (Figure 3)

These calculations simulate pressing a single layer by generating random gap spacings using input statistical parameters. Typically you request multiple replicates to see expected scatter in experimental results. All timber elements are assumed to be linear elastic. The calculations use the decoupled analysis.

# Modeling Parameters

The parameters that affect this calculation are `Emean`, `Zmean`, `Zstd`, `ell`, `elements`, `reps`, `distribution`, `layerOut`, and `panelOut`. Values for all other parameters are ignored.

# Output

The output depends on settings for `layerOut` and `panelOut`

- `layerOut` - 1 to output area in contact as function of deformation, 2 to get just pressure plot, 3 to get both, or 0 to suppress layer output. To get area in contact as function of pressure, cross plot any area curve as a function of the corresponding pressure curve (note: this cross plot can be done in PublishPlot for Mac using the "Data" tab of the plot inspector. Choose the area plot and select option "vs" with the pressure plot. PublishPlotJ doe not yet have this cross-plotting option).
- `panelOut` - 1 to output area in contact as a function pressure, 1 to get pressure as a function of deformation, 3 to get both or 0 to suppress panel output