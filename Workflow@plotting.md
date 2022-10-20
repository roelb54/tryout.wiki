### Plotting Functions
1. `plt_wrap()`
2. `plot_rate()`
3. `plot_ratio()`
4. `plot_prop()`
5. `plot_dead()`
6. `plot_perc()`


## 1. Main Plot Wrapper

### Description

`plt_wrap()` will generate a set of plots and write out a .pdf to a file. The exact plots generated will depend on the `plot_type` and if the country is included in the `hivlist`. 


### Usage

`plt_wrap(dl, undmg, tc, cc, yrangex = c(1980, 2050), bl_only = TRUE, plot_type = "summary")`


### Arguments

| Argument    |  Description  |
| :---------: | :-------------|
| `dl`        | List of data processed by `disaggregator()` from [`output_cleaning.R`](./Workflow@OutputCleaning)|
| `undmg`     | UN demography data|
| `tc`        | Target file |
| `cc`        | IS03 country code |
| `yrangex`   | The range of years to plot |
| `bl_only`   | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`)|
| `plot_type` | Determine what plots to produce. Options are `"summary"`, `"detailed"`, `"split_prop"`, and `"fvd"`. The default is `plot_type = "summary"`. Descriptions of what plots are produced from each option for `plot_type` are explained further [here](./Workflow@plottingprocess). |

<br /> 


### Output

Will generate all plots for a given output list. If `bl_only = TRUE`, only the baseline plots will be generated, otherwise the intervention plots will be generated as well. 


***

The following plotting functions are referenced within `plot_wrap()`

## 2. Plot rates per 100,000

### Description

`plot_rate()` will generate rate plots, for example: the incidence, prevalence, notifications, and mortality rate plots.

### Usage

`plot_rate(dtn, targets_dt = NULL, all_age_only = F, leg = F, yrange = c(1980, 2050), mode = "S", bl_only = TRUE)`

### Arguments

| Argument  |  Description  |
| :-------: | :-------------|
| `dtn`          | List element of data processed by `disaggregator()` from `output_cleaning.R` with the name 'rate'. <br /> Examples: `dtn = opl$rate$incidence`, `dtn = opl$rate$mortality`, `dtn = opl$rate_hiv$tbincidencehiv`, etc. |
| `targets_dt`   | Target file |
| `all_age_only` | Should _only_ the plots for all ages be generated, or should plots by age groups also be generated. The default is to plot by age groups as well (`all_age_only = FALSE`) |
| `leg`          | If the legend should be included on the plot |
| `yrange`       | The range of years to plot |
| `mode`         | Should the plots be generated as (`"R"`)ibbons or (`"S"`)ingle runs? The default is to generate plots as single runs (`mode = "S"`) |
| `bl_only`      | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`) |

<br /> 

***

## 3. Plot ratios

### Description

`plot_ratio()` will generate ratio plots, for example: the SES group and clinical/subclinical ratio plots.

### Usage

`plot_ratio(dtn, targets_dt = NULL, all_age_only = F, leg = F, yrange = c(1980, 2050), mode = "S", bl_only = TRUE)`


### Arguments

| Argument  |  Description  |
| :-------: | :-------------|
| `dtn`          | List element of data processed by `disaggregator()` from `output_cleaning.R` with the name 'ratio'. <br /> Examples: `dtn = opl$ratio$SES_PRR`, `dtn = opl$ratio$DSDC_PRR` |
| `targets_dt`   | Target file |
| `all_age_only` | Should _only_ the plots for all ages be generated, or should plots by age groups also be generated. The default is to plot by age groups as well (`all_age_only = FALSE`) |
| `leg`          | If the legend should be included on the plot |
| `yrange`       | The range of years to plot |
| `mode`         | Should the plots be generated as (`"R"`)ibbons or (`"S"`)ingle runs? The default is to generate plots as single runs (`mode = "S"`) |
| `bl_only`      | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`) |

<br /> 

***

## 4. Plot proportions

### Description

`plot_prop()` will generate proportion plots, for example: proportions of TB states over time, proportions of HIV states over time, etc. 

### Usage

`plot_prop(dtn = NULL, targets_dt = NULL, all_age_only = F, leg = F, yrange = c(1980, 2050), mode = "S", bl_only = TRUE)`


### Arguments
| Argument       |  Description  |
| :------------: | :-------------|
| `dtn`          | List element of data processed by `disaggregator()` from `output_cleaning.R` with the name 'prop'. <br /> Examples: `dtn = opl$prop$tb_state`, `dtn = opl$prop$hiv_state`, `dtn = opl$ranged$prop$inc_split`, etc. |
| `targets_dt`   | Target file |
| `all_age_only` | Should _only_ the plots for all ages be generated, or should plots by age groups also be generated. The default is to plot by age groups as well (`all_age_only = FALSE`) |
| `leg`          | If the legend should be included on the plot |
| `yrange`       | The range of years to plot |
| `mode`         | Should the plots be generated as (`"R"`)ibbons, (`"S"`)ingle runs, or (`"C"`)olumns? The default is to generate plots as single runs (`mode = "S"`) |
| `bl_only`      | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`)  |

<br /> 

***

## 5. Plot HIV deaths on a log10 scale - _HIV countries only_

`plot_dead()` will plot HIV deaths over time


### Usage
`plot_dead(dtn = NULL, all_age_only = F, leg = F, yrange = c(1980, 2050), mode = "S", bl_only = TRUE)`


### Arguments

| Argument       |  Description  |
| :------------: | :-------------|
| `dtn`          | List element of data processed by `disaggregator()` from `output_cleaning.R` with the name 'value'. <br /> Examples: `dtn = opl$value$dead_split`|
| `all_age_only` | Should _only_ the plots for all ages be generated, or should plots by age groups also be generated. The default is to plot by age groups as well (`all_age_only = FALSE`) |
| `leg`          | If the legend should be included on the plot |
| `yrange`       | The range of years to plot |
| `mode`         | Should the plots be generated as (`"R"`)ibbons, (`"S"`)ingle runs, or (`"C"`)olumns? The default is to generate plots as single runs (`mode = "S"`) |
| `bl_only`      | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`) |

<br /> 

***

## 6. Plot percentages - _HIV countries only_

### Description

`plot_perc()` will generate percent plots, for example: the HIV prevalence and ART coverage.

### Usage

`plot_perc(dtn, targets_dt, all_age_only = F, leg = F, yrange = c(1980, 2050), mode = "S", bl_only = TRUE)`

### Arguments

| Argument       |  Description  |
| :------------: | :-------------|
| `dtn`          | List element of data processed by `disaggregator()` from `output_cleaning.R` with the name 'percent'. <br /> Examples: `dtn = opl$percent$artcoverage`, `dtn = opl$percent$hivprevalence`|
| `targets_dt`   | Target file |
| `all_age_only` | Should _only_ the plots for all ages be generated, or should plots by age groups also be generated. The default is to plot by age groups as well (`all_age_only = FALSE`) |
| `leg`          | If the legend should be included on the plot |
| `yrange`       | The range of years to plot |
| `mode`         | Should the plots be generated as (`"R"`)ibbons or (`"S"`)ingle runs? The default is to generate plots as single runs (`mode = "S"`) |
| `bl_only`      | Should the intervention runs be plotted? The default is to plot only the no new vaccine runs (`bl_only = TRUE`)  |


<br /> 
