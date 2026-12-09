# Modeling Pressure and Contact Area When Pressing Cross-Laminated Timber Layers

The python code is this project is set up to reproduce plots in Figures 2 to 9 in the paper:

> Modeling the Role of Lamella Thickness Variations When Fabricating
> Cross Laminated Timber Panels
> 
> By: [John A. Nairn](https://www.cof.orst.edu/cof/wse/faculty/Nairn/) and Lech Muszynski (2026)

In other words, the code is hard-coded to set some variables to match values used in the paper. This python code, however, can be used by others to model a different set of parameters. Most commonly, users would want to set all physcial properties to match their experimental or plant processing conditions. This page explains which parameters can be adjusted for each of the calculations. The calculations are selected by figure number. This page clarifies the physical interpretation of each figure.

## Modeling Parameter Variables

The following lists all parameters used in the python code, although not all parameters are used in all calculation types.

**Physical Properties**

These parameters give mechanical and physical properties of the timber elements and statistical variations in gap spacings.

- `Emean` - mean transverse modulus of the timber elements (in MPa)
- `Estd` -  modulus standard deviation (in MPa)
- `H` - linear hardening parameter 0 <=H < 1. Use -1 for linear elastic elements
- `ey` - yield strain when using linear hardening (in %)
- `ell` - maximum element thickness (in mm)
- `Zmean` - mean gap spacing (in mm)
- `Zstd` - ap standard deviation (in mm)

**Distibution**

The paper used log-normal distributions for all calculations to facilitate comparison to analytical results for infinite element layers. The code can use either a log-normal distribution in gaps or a normal distribution in timber element thickness. When using a normal distribution, mean and standard deviation for thickness are calculated internally as listed below.

- `distribution` - use 0 for log-normal distibution or 1 for normal distibution
- `tmean = ell - 2*Zstd` - mean thickness is set to two standard deviations below the maximum thickness
- `tstd = Zstd` - thickness standard deviation is same as the gap standard deviation

**Modeling and Panel Properties**

These parameters control the type of calculation being done

- `coupled` - 0 for decoupled analysis or 1 for coupled analysis
- `nlayers` - number of layers in panel
- `elements` - number of discrete elements in each layer
- `reps` - number of replicates in discrete calculations

**Output Options**

The follow parameters control the output options:

- `layerOut` - 1 to output area in contact as function of deformation, 2 to get just pressure plot, 3 to get both, or 0 to suppress layer output. To get area in contact as function of pressure when output is function of deformation, cross plot the area curve as a function of the corresponding pressure curve (note: this cross plot can be done in PublishPlot for Mac using the "Data" tab of the plot inspector. Choose the area plot and select option "vs" with the pressure plot. PublishPlotJ does not yet have this cross-plotting option).
- `panelOut` - 1 to output area in contact as a function pressure, 1 to get pressure as a function of deformation, 3 to get both, or 0 to suppress panel output
- `pToPlot` - max pressure to plot only used for `panelOut > 0` (in MPa)
- `npts` - number of points in plot only used for `panelOut > 0`

Note that `panelOut` was implemented when the option to model multilayer panels was implemented. Although it was intended for multilayer panels, it works for single layer calculations as well. An advantage of using `panelOut` instead of `layerOut` for single layer results is that you can use `pToPlot` to limit the output to a specified maximum pressure and that the area fraction in contact is output as a function of pressure instead of deformation without needed post-calculation cross plotting.

## Implementing New Parameters

To add new parameters to any calculations stype, do the following:

- Refer to that style (based on figure number) in this Wiki index to see which variables can be altered.
- Find the block of code in `main.py` following the line `if fig == #:` where `#` is the modeling style you want to change
- Set new variables in the block below that lines as desired. To get user-input for variables, you can set `var` using
  ```
  var = utils.ask_number(prompt, default=None, kind=float):
  ```
  where `prompt` is prompt to user, `default` is default value (if use types return with no entry), and `kind` is type of value to be entered (usually float or int)
- Be careful *not* to set variables that change the type of model intended for each plot style. See Wiki page on each style for details.

