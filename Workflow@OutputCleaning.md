## Output Cleaning Functions

A number of functions used to clean the concatenated output and provided in the [`output_cleaning.R`](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/R/workflow/output_cleaning.R) script. The main functions used are described below.

***

## 1. Disaggregator


### Description
`disaggregator()` takes the main concatenated_output file and splits it into various components (incidence, prevalence, mortality, notifications etc.) This one functions works for both HIV and nonHIV countries, assuming that beforehand a list (called `hivlist`) containing the ISO3 country codes for HIV countries is created (see [here](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/Run_VxImpactEstimation.R) for an example).  

<br />

### Usage
`disaggregator(main_dt, cc, econ_output = FALSE, split_incidence = FALSE)`

<br />

### Arguments

| Argument          |  Description  |
| :---------------: | :-------------|
| `main_dt`         | A table of concatenated output |
| `cc`              | ISO3 country code |
| `econ_output`     | Should the specific econ output be calculated? Default is no (`FALSE`) to avoid unnecessary output.|
| `split_incidence` | Should the incidence be split into the various sources (ex. from relapse, from new infection etc.)? Default is no (`FALSE`) to avoid unnecessary output. |

<br />

### Output

Running `disaggregator()` will produce a list `opl` with components:

| Element                       |  Description  |
| :---------------------------- | :-------------|
| opl$model_demog_clean         | Model population (in 1000s) for year _t_ |
| opl$rate$incidence            | TB incidence rate per 100,000 population (`Value`) and absolute number of incident cases in 1000s (`Raw_Value`) in year _t_ |
| opl$rate$prevalence           | TB prevalence per 100,000 population (`Value`) and absolute number of prevalent cases in 1000s (`Raw_Value`) in year _t_|
| opl$rate$mortality            | TB mortality rate per 100,000 population (`Value`) and absolute number of deaths in 1000s (`Raw_Value`) in year _t_|
| opl$rate$notifications        | TB notification rate per 100,000 population (`Value`) and absolute number of notifications in 1000s (`Raw_Value`) in year _t_ |
| opl$ratio$SES_PRR             | Absolute number of TB incident cases in SES_High (in 1000s) divided by absolute number of TB incident cases in SES_low (in 1000s) in year _t_ |
| opl$ratio$DSDC_PRR            | Absolute number of individuals in DS (in 1000s) divided by absolute number of individuals in DC + DS (in 1000s) in year _t_|
| opl$prop$tb_state             | Absolute number (in 1000s) and proportion of individuals (absolute number divided by total alive population) in each TB state in year _t_ |
| opl$prop$vx_state             | Absolute number (in 1000s) and proportion of individuals (absolute number divided by total alive population) in each vaccine state in year _t_ |
| opl$ranged$rate$incidence     | Minimum, median, and maximum rate per 100,000 population for opl$rate$incidence in year _t_ |
| opl$ranged$rate$prevalence    | Minimum, median, and maximum rate per 100,000 population for opl$rate$prevalence in year _t_|
| opl$ranged$rate$notifications | Minimum, median, and maximum rate per 100,000 population for opl$rate$notifications in year _t_ |
| opl$ranged$rate$mortality     | Minimum, median, and maximum rate per 100,000 population for opl$rate$mortality in year _t_|
| opl$ranged$ratio$SES_PRR      | Minimum, median, and maximum for opl$ratio$SES_PRR in year _t_|
| opl$ranged$ratio$DSDC_PRR     | Minimum, median, and maximum for opl$ratio$DSDC_PRR in year _t_ |
| opl$ranged$prop$tb_state      | Minimum, median, and maximum for opl$prop$tb_state in year _t_|
| opl$ranged$prop$vx_state      | Minimum, median, and maximum for opl$prop$vx_state in year _t_ |

<br />
<br />

In addition to the above, for _HIV_ countries, the following will be produced:

| Element                          |  Description  |
| :------------------------------- | :---------------|
| opl$rate_hiv$tbincidencehiv      | TB incidence rate in PLHIV per 100,000 total population (`Value`) and absolute number of incident TB cases in PLHIV in 1000s (`Raw_Value`) in year _t_ |
| opl$rate_hiv$tbprevalencehiv     | TB prevalence in PLHIV per 100,000 total population (`Value`) and absolute number of prevalent TB cases in PLHIV in 1000s (`Raw_Value`) in year _t_ |
| opl$rate_hiv$tbnotificationshiv  | TB notification rate in PLHIV per 100,000 total population (`Value`) and absolute number of TB notifications in PLHIV in 1000s (`Raw_Value`) in year _t_ |
| opl$rate_hiv$tbmortalityhiv      | TB mortality rate in PLHIV per 100,000 total population (`Value`) and absolute number of TB deaths in PLHIV in 1000s (`Raw_Value`) in year _t_ |
| opl$percent$hivprevalence        | Absolute number (in 1000s) and proportion of PLHIV in year _t_ (absolute number divided by total population) |
| opl$percent$artcoverage          | Absolute number of PLHIV on ART (in 1000s) and proportion of PLHIV on ART in year _t_ (absolute number on ART divided by total number of PLHIV)|
| opl$prop$hiv_state               | Absolute number (in 1000s) and proportion of individuals (absolute number divided by total alive population) in each HIV state in year _t_ |
| opl$value$dead_split             | Absolute number of HIV deaths (in 1000s) disaggregated by HIV state in year _t_|
| opl$ranged$prop$hiv_state        | Minimum, median, and maximum for opl$prop$hiv_state in year _t_ |
| opl$ranged$value$dead_split      | Minimum, median, and maximum for opl$value$dead_split in year _t_ |
<br />
<br />


If `split_incidence = TRUE`, the following will be produced:
| Element                          |  Description  |
| :------------------------------  | :-------------|
| opl$prop$inc_split               | Proportion of total incidence rate per 100,000 population disaggregated by LF, LS, and R states |
| opl$prop$inc_split_single        | Proportion of total incidence rate per 100,000 population disaggregated by LF, LS, R: Relapse and R: Reinfection |
| opl$prop$inc_split_cause         | Proportion of total incidence rate per 100,000 population disaggregated by **Recent Infection** (LF + R: Reinfection) or **Relapse/Reactivation** (LS + R: Relapse)|
| opl$ranged$prop$inc_split        | Minimum, median, and maximum for opl$prop$inc_split in year _t_ |
| opl$ranged$prop$inc_split_single | Minimum, median, and maximum for opl$prop$inc_split_single in year _t_ |
| opl$ranged$prop$inc_split_cause  | Minimum, median, and maximum for opl$prop$inc_split_cause in year _t_ |

<br />
<br />

If `econ_output = TRUE`, the following will be produced:

| Element.            |  Description  |
| :------------------ | :-------------|
| opl$SES_num         | Absolute number of incident TB cases (in 1000s) for year _t_ by SES strata |
| opl$SES_notif       | Absolute number of TB treatment notifications (in 1000s) for year _t_ by SES strata |
| opl$SES_trt_success | Absolute number of individuals (in 1000s) who had a treatment outcome (completed, failed, or died) for year _t_ by SES strata |
| opl$Vxa_num         | Absolute number of individuals who were vaccinated (in 1000s) for year _t_ |
| opl$HIV_num         | Absolute number of individuals in each specific TB/HIV state (in 1000s) for year _t_ |




***

## 2. Pathfinder


### Description
`path_finder()` sets the paths for where the input files must be located in order to use the post-processing scripts. Used when reading in the concatenated_output files to use with `disaggregator()`.


### Usage
`path_finder(cc, bl_only = TRUE, econ_output = FALSE, var_target = "target.csv")`


### Arguments

`cc` = ISO3 country code

`bl_only` = whether only the baseline concatenated output file should be loaded in. Default is TRUE. 

`econ_output` = whether econ specific concatenated files should be loaded in. Default is FALSE.

`var_target` = allows for variable target files to be specified (so they don't all have to be named target.csv, used when plotting disaggregated incidence with varying target values). Default is `var_target = "target.csv"`

### Output

Creates a list, with each component representing the file path requirements for one of: the `concatenated_output*.fst` files, the `concatenated_deaths*.fst` files, the UN demographic data and the `target.csv` file. Will give an error if the path is not found. Also creates file paths and directories for further post-processing functions. 


***

## 3. Age Group Converter 

### Description
`agc()` takes a data.table with `age_from` and `age_thru` columns and converts into one AgeGrp column. 


### Usage
`agc(dt, econ_output = FALSE)`


### Arguments
`dt` = a data.table with `age_from` and `age_thru` columns to convert.

`econ_output` = essentially if the age groups are single ages or not, used with econ_output generating.
