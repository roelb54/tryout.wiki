## Plotting Process

We are using `drake` for plotting. The types of plots that we have so far are:
1. No new vaccine plots
     * Summary plots
     * Detailed plots
     * Disaggregated proportions plots
2. Vaccine plots
     * Pessimistic scenario
     * Basecase scenario
     * Optimistic scenario
3. Aggregated vaccine impact plots

<br /> 

The script: [Run_plotting.R](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/Run_Plotting.R) will give the calls for each of the plots, reminders, and a short description.

<br /> 

Each plotting type will have two `drake` associated files, with `X` corresponding to the type of plot (summary, detailed, etc.):
- `_drake_workflow_X.R`
- `R/drake_workflow_X.R`


<br /> 

A vector of HIV IS03 country codes (`hivlist`) is provided in each `_drake_workflow_X.R`. This is how the subsequent functions know whether the countries are HIV or nonHIV. 

```
    hivlist <- c("BWA", "CAF", "CIV", "CMR", "GAB", "GHA", "GMB", "GNB",
                 "GNQ", "GUY", "KEN", "LSO", "MOZ", "MWI", "NAM", "RWA",
                 "SWZ", "TGO", "TZA", "UGA", "ZAF", "ZMB", "ZWE")
```
<br /> 

## 0. Set-up
1. Ensure that the ISO3 country code for the countries you want to generate plots for are included in `clist.txt`
2. Ensure the assets folder includes all necessary files as indicated below

_NOTE: The concatenated output fsts will automatically be created in the correct format when using the example script [here](https://github.com/lshtm-tbmg/tbvax/blob/current/GenConcat_vx.R). To use with plotting, you can copy the IS03 concatenated output folder, and merge with the folder already in tbvax-plot/assets/countries._

For plotting, there are hard requirements for the locations of the following files:

```
assets/
├── countries/
│   └── ISO3_countrycode/
│       ├── data/
│       │    └── demographics.csv
│       ├── parameters/
│       │    ├── XMLinput.xml
│       │    └── target.csv
│       ├── concatenated_output.fst
│       │ 
│       ├── pessimistic/ 
│       │    ├── concatenated_output[pessimistic_high_10y_PPI_Ado].fst
│       │    └── etc. 
│       │ 
│       ├── basecase/ 
│       │    ├── concatenated_output[basecase_high_10y_PPI_AdoAdu].fst
│       │    └── etc. 
│       │ 
│       └── optimistic/ 
│            ├── concatenated_output[optimistic_high_10y_PPI_AdoAdu].fst
│            └── etc. 
│       
├── LMIC_incomelevels.csv [Required for plotting aggregate vaccine impact estimates]
│
└── countryspecificdata_Vxyear.csv [Required for plotting aggregate vaccine impact estimates]



```



## 1. No New Vaccine Plots

| Plot Type                 | Directly Associated Files |  To Generate                                |  Resulting Filename and Location |
| :-------                  | :------------------------ | :---------------------------- | :-------------:|
| summary                   | `_drake_workflow_sum.R` <br /> `R/drake_workflow_sum.R` | `drake::r_make(source = "_drake_workflow_sum.R")` | `output/plots/IS03_summary.pdf`|
| detailed                  | `_drake_workflow_det.R` <br /> `R/drake_workflow_det.R` |`drake::r_make(source = "_drake_workflow_det.R")` | `output/plots/IS03_detailed.pdf`|
| disaggregated <br /> proportions | `_drake_workflow_prop.R` <br /> `R/drake_workflow_prop.R` |`drake::r_make(source = "_drake_workflow_prop.R")`| `output/plots/split_proportions/IS03_prop.pdf`|

<br /> 

Running the above will produce the following plots for all countries over time:

####  `plot_type = "summary" -> IS03_summary.pdf` (plots for _all ages_ only)

All countries will include:
- TB incidence rate 
- TB prevalence
- TB notification rate
- TB mortality rate
- SES Group ratio
- Demography trends

HIV countries will additionally include:
- TB incidence rate in PLHIV 
- TB mortality rate in PLHIV
- HIV incidence rate
- HIV prevalence
- ART coverage

<br /> 


#### `plot_type = "detailed" -> IS03_detailed.pdf` (plots disaggregated by _age group_)

All countries will include:
- TB incidence rate 
- TB prevalence 
- TB notification rate
- TB mortality rate
- SES Group ratio
- Subclinical/Clinical TB ratio

HIV countries will additionally include:
- TB incidence rate in PLHIV
- TB prevalence in PLHIV 
- TB notification rate in PLHIV
- TB mortality rate in PLHIV 
- HIV incidence rate
- HIV prevalence 
- ART coverage 
- HIV deaths 


<br /> 

#### `plot_type = "split_prop" -> IS03_prop.pdf` (plots disaggregated by _age group_)

All countries will include:
- Proportion of the population in each TB state
- Incidence disaggregated proportions (from Lf, Ls, R)
- Incidence disaggregated proportions by all sources (from Lf, Ls, R: relapse, R:reinfection)
- Incidence disaggregated proportions by recent infection or reactivation/relapse


HIV countries will additionally include:
- Proportion of the population in each HIV state


<br /> 


## 2. Vaccine Plots

| Vaccine Scenario | Directly Associated Files |  To Generate     |  Resulting Filename and Location |
| :--------------- | :------------------------ | :--------------- | :-------------------------------:|
| pessimistic      | `_drake_vx_pessimistic.R` <br /> `R/drake_workflow_vx.R` | `drake::r_make(source = "_drake_vx_pessimistic.R")` | `output/plots/pessimistic/IS03_fvd.pdf`|
| basecase         | `_drake_vx_basecase.R` <br /> `R/drake_workflow_vx.R`    | `drake::r_make(source = "_drake_vx_basecase.R")`    | `output/plots/basecase/IS03_fvd.pdf`|
| optimistic      | `_drake_vx_optimistic.R` <br /> `R/drake_workflow_vx.R` | `drake::r_make(source = "_drake_vx_optimistic.R")` | `output/plots/optimistic/IS03_fvd.pdf`|

<br /> 

#### `plot_type = "fvd" -> IS03_fvd.pdf` (_"full vaccine diagnostics"_ :plots disaggregated by _age group_ and by _vaccine_)

All countries will include:
- TB incidence rate  
- TB prevalence 
- TB notification rate
- TB mortality rate
- SES Group ratio
- Subclinical/Clinical TB ratio
- Proportion of the population in each TB state
- Proportion of the population in each vaccine state


HIV countries will additionally include:
- TB incidence rate in PLHIV
- TB prevalence in PLHIV 
- TB notification rate in PLHIV
- TB mortality rate in PLHIV 
- HIV incidence rate
- HIV prevalence 
- ART coverage 
- HIV deaths 


<br /> 

