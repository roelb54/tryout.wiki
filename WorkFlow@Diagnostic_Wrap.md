***

## Generate Diagnostic Plots

### Description
`diagnostic_wrap` creates a set of diagnostic plots, given a list of data.frames (typically arising from AutoEmulate) and the corresponding output targets.


### Usage
`diagnostic_wrap(waves, targets, ...)`

### Arguments

| Argument      |  Description  |
| :-----------: | :-------------|
| `waves` *Required*     | The list of data.frames corresponding to the wave results (potentially from csvs) |
| `targets` *Required*         | The (named) list of output targets, either as `(val, sigma)` pairs or as `(max, min)` pairs |
| `output_names`      | The names of the outputs to plot |
| `input_names`  | The names of the inputs to plot |
| `directory`    | The directory in which to save output plots (as png) |
| `s.heights`      | The image widths for each of the four plots |
| `s.widths`     | The image heights for each of the four plots |
| `include.norm` | Should the normalized-target plots be included? Default: TRUE |


### hmer Functions Explicitly Referenced Within `diagnostic_wrap`

1. `simulator_plot`

2. `wave_points`

3. `wave_values`

4. `wave_dependencies`

***

## Initial requirements

### 1. Waves

A list of data frames/tables. Each row is an individual parameter set. Columns are the input parameters and output values.

**Example (first few lines of first data.frame).**

| eta  | chi | j1A0  | j2A0 | j3A0 | j4A0 | kappa | muDc | muK | pEhigh | phiS | pR | pT | rho | sageA15 | sigma | theta | zeta | multiplier | TB_subclinpr_0_992019.5 | TB_prr_0_992019.5 | TB_inci_0_142019.5 | TB_inci_15_992019.5 | TB_inci_0_992019.5 | TB_notif_0_142019.5 | TB_notif_15_992019.5 | TB_notif_0_992019.5 | TB_deaths_0_992019.5 | TB_relapse_prop_0_992019.5 |
| :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| 0.51527697 | 0.1306661 | 0.9524154 | 0.39202060 | 0.5115072 | 0.16653102 | 0.015715928 | 0.06908696 | 0.017359219 | 0.235029879 | 0.03964967 | 0.6818034 | 0.001350562 | 0.021613870 | 0.939791383 | 0.0004736671 | 0.09262704 | 7.753685 | 0.76116268 | 0.07743873 | 0.898672345 | 1312.9123 | 1400.4945 | 1384.9241 | 312.14149 | 1090.4058 | 952.0456 | 152.245601 | -0.5646442 |
| 0.33456126 | 0.1270807 | 0.5942525 | 0.41536900 | 0.3776475 | 0.37760139 | 0.007817079 | 0.05897109 | 0.019734953 | 0.888365343 | 0.03081296 | 0.6414456 | 0.004367279 | 0.008431168 | 0.577848384 | 0.0006717475 | 0.08623406 | 6.520397 | 0.09245529 | 0.06872480 | 0.011171282 | 1056.2171 | 1173.4393 | 1152.5995 | 335.96021 | 824.5087 | 737.6543 | 94.091288 | -0.6054791 |
| 0.06953317 | 0.1471451 | 0.1157094 | 0.31729541 | 0.9212781 | 0.04552189 | 0.015301790 | 0.16061962 | 0.014487951 | 0.008363659 | 0.04240776 | 0.6060520 | 0.001244723 | 0.027297140 | 0.198758827 | 0.0007415235 | 0.07745094 | 1.482643 | 0.22634824 | 0.14921765 | 1.489241974 | 3563.5609 | 5648.8934 | 5278.1621 | 24.23026 | 1443.2354 | 1190.9640 | 765.322910 | -0.7006900 |


<br/>

### 2. Targets

A named list of targets. The names should correspond with the outputs given in the data.frames.

**Example.**

```
list(TB_subclinpr_0_992019.5 = c(0.361, 0.797),
     TB_prr_0_992019.5 = c(0.575, 0.801),
     TB_inci_0_142019.5 = c(12.53535, 16.84438),
     TB_inci_15_992019.5 = c(57.36077, 77.64069),
     TB_inci_0_992019.5 = c(49.72856, 66.46749),
     TB_notif_0_142019.5 = c(2.085883, 3.128825),
     TB_notif_15_992019.5 = c(48.98468, 73.47701),
     TB_notif_0_992019.5 = c(40.63458, 60.95187),
     TB_deaths_0_992019.5 = c(2.1, 2.6),
     TB_relapseprop_0_992019.5 = c(-0.045, -0.025)
)
```

### 3. Output Names

The list of outputs to plot. If not provided, defaults to `names(targets)`

**Example.**

```c("TB_subclinpr_0_992019.5", "TB_inci_0_142019.5", "TB_notif_0_142019.5")```

### 4. Input Names

The list of inputs to plot. If not provided, defaults to all columns in data.frame that are *not* in `output_names` above.

**Example.**

```c("eta", "muK", "pT", "sageA15")```

### 5. Directory

The place to save the plots (if desired). If a folder is designated, it must contain the trailing slash; otherwise the last argument of the directory is treated as a unique identifier for the set of plots.

**Example.**

```
"C:/Users/<USERNAME>/Documents/TestPlots/" # Saves four plots into TestPlots
"C:/Users/<USERNAME>/Documents/TestPlots/unique-ident" # Saves the same four plots, but all filenames have `unique-ident` at the start
```

### 6-7. Heights and Widths

The relevant heights and widths of the saved plots (if directory is provided). Default is `rep(1000, 4)`. For square plots, only `s.heights` can be provided; `s.widths` inherits this parameter choice. Values are recycled if the vector provided is fewer than 4 numbers.

### 8. Normalized plots

If `include.norm = TRUE`, then the `simulator_plot` and `wave_dependencies` functions are called twice: once with `normalize = FALSE` and once with `normalize = TRUE`. The `normalize` argument determines whether the plot window is chosen relative to the complete ranges of the output data, or whether it is rescaled or recentred so that the target bounds are central in the plot (and some output points are omitted from the window). This option can be useful when some target bounds are much smaller than others (or much smaller relative to the proposed output values), so as not to obscure the behaviour of points close to the smaller target bounds. 

### Optional parameters

A multitude of things that can be passed to parent functions.

**Example.**

```
p_size = 0.8 # Controls point size in pairs plots
l_wid = 0.95 # Controls line widths in output plots
wave_numbers = 1:3 # Controls which waves are plotted in simulator_plot
restrict = TRUE # Truncates wave_values output to only include 'problematic' outputs
```

***

