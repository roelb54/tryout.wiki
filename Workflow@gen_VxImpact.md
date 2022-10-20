## Vaccine Impact Estimation Functions

Within the gen_VxImpact.R script, there are 4 functions that are used to estimate vaccine impact. For an example of how to use the vaccine impact estimation functions, please see [here](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/Run_VxImpactEstimation.R). 

***

## 1. Calculate point estimates of rate reductions (cases or deaths)

### Description

`vxie_pe()` (_vaccine impact estimation - point estimate_) takes a table pre-processed using `disaggregator()` from `output_cleaning.R` and calculates the rate reductions of the vaccine compared to baseline 



### Usage

`vxie_pe(dtn, target_yrs, vx_start_year)`


### Arguments

| Argument        |  Description  |
| :-----------:   | :-------------|
| `dtn`           | List element (processed by `disaggregator()` from `output_cleaning.R`) <br /> Ex. `dtn = opl$rate$incidence`|
| `target_yrs`    | The years for calculating rate reductions. The years must be specified in 0.5. <br /> Ex. `target_yrs = c(2030.5, 2035.5, 2050.5)`|
| `vx_start_year` | The year that vaccination started. <br /> Ex. `vx_start_year = 2028` (for the optimistic scenario) or a country specific year for other scenarios. |


<br /> 


### Output

Running `vxie_pe()` will produce a list with the following elements:

| Element |  Description  |
| :----:  | :-------------|
| concat  | A data.table with one row per year, vaccine scenario and UID with the estimates of the rate reduction: (baseline - intervention)/baseline |
| ranged  | A data.table with one row per vaccine scenario with the minimum, median, and maximum estimates of the rate reduction |
| raw     | A data.table with as many rows per vaccine scenario as there are UIDS, which each row giving the estimate of the rate reduction per UID |


<br /> 

***

## 2. Calculate cumulative averted numbers (treatments, cases, or deaths)

### Description

`vxie_rcum()` (_vaccine impact estimation - cumulative_) takes a table pre-processed using `disaggregator()` from `output_cleaning.R` and calculates the  cumulative averted numbers of the specified indicator (notifications, cases, deaths) for the vaccine compared to baseline 



### Usage

`vxie_rcum(dtn, target_yrs, vx_start_year)`


### Arguments

| Argument        |  Description  |
| :-----------:   | :-------------|
| `dtn`           | List element (processed by `disaggregator()` from `output_cleaning.R`) <br /> Ex. `dtn = opl$rate$notifications` |
| `target_yrs`    | The years for calculating cumulative averted numbers. The years must be specified in 0.5. <br /> Ex. `target_yrs = c(2030.5, 2035.5, 2050.5)`|
| `vx_start_year` | The year that vaccination started. <br /> Ex. `vx_start_year = 2028` (for the optimistic scenario) or a country specific year for other scenarios. |

<br /> 

### Output

Running `vxie_rcum()` will produce a data.table with the cumulative absolute difference between the baseline and vaccine runs for the specified indicator (notifications, incidence, mortality) for each vaccine scenario, target year, and UID.


<br /> 



***

## 3. Calculate median + 95% UI rate reductions (cases or deaths) by WHO region and income group

### Description

`gen_rate_reductions()` takes a data.table pre-processed using `vxie_pe()` and calculates the median and 95% UI rate reductions for cases or deaths by WHO Region and Income Group



### Usage

`gen_rate_reductions(dtn, target_yrs, target_agegrp)`

### Arguments

| Argument        |  Description  |
| :-----------:   | :-------------|
| `dtn`           | The `$raw` list element processed by `vxie_pe()` <br /> Ex.`dtn = vxie_pe()$raw` |
| `target_yrs`    | The years for calculating cumulative averted numbers. The years must be specified in 0.5. <br /> Ex. `target_yrs = 2050.5`|
| `target_agegrp` | The age groups for calculating cumulative averted numbers. <br /> Ex. `target_agegrp = "[0,99]"` |


<br /> 

### Output

A table with the following:

| Column       |  Description  |
| :---------:  | :-------------|
| GroupingType | `"WHO"` or `"Income"`   |
| Group        | Specific WHO Region (`"AFR"`, `"AMR"`, `"EUR"`, `"EMR"`, `"SEAR"`, `"WPR"`) or World Bank Income Group (`"LIC"`, `"LMIC"`, `"UMIC"`)  |
| AgeGrp       | `"[0, 99]"` or `"[0, 14]"` or `"(15, 99]"` |
| Vaccine      | The specific implementation scenario and vaccine characteristics, Ex. `pessimistic_high_LL_PPI_Ado` |
| Indicator    | The epidemiologic measure to calculate the rate reduction on, Ex. `incidence`, `mortality`   |
| Median       | The median estimate of the rate reduction |
| Lower        | The lower bound (2.5th percentile) estimate of the rate reduction |
| Upper        | The upper bound (97.5th percentile) estimate of the rate reduction  |

<br /> 


***

## 4. Calculate median + 95% UI cumulative averted numbers (treatments, cases, or deaths) by WHO region and income group

### Description

`gen_averted_n()` takes a table pre-processed using `vxie_rcum()` and calculates the median and 95% UI cumulative averted treatments, cases, or deaths by WHO Region and Income Group


### Usage

`gen_averted_n(dtn, target_yrs, target_agegrp)`


### Arguments

| Argument        |  Description  |
| :-----------:   | :-------------|
| `dtn`           | The table processed by `vxie_rcum()`|
| `target_yrs`    | The years for calculating cumulative averted numbers. The years must be specified in 0.5. <br /> Ex. `target_yrs = 2050.5`|
| `target_agegrp` | The age groups for calculating cumulative averted numbers. <br /> Ex. `target_agegrp = "[0,99]"` |

### Output

A table with the following:

| Column       |  Description  |
| :---------:  | :-------------|
| GroupingType | `"WHO"` or `"Income"`   |
| Group        | Specific WHO Region (`"AFR"`, `"AMR"`, `"EUR"`, `"EMR"`, `"SEAR"`, `"WPR"`) or World Bank Income Group (`"LIC"`, `"LMIC"`, `"UMIC"`)  |
| AgeGrp       | `"[0, 99]"` or `"[0, 14]"` or `"(15, 99]"` |
| Vaccine      | The specific implementation scenario and vaccine characteristics, Ex. `pessimistic_high_LL_PPI_Ado` |
| Indicator    | The epidemiologic measure to calculate the cumulative numbers averted on, Ex. `notifications` |
| Median       | The median estimate of the cumulative number averted (in 1000s) |
| Lower        | The lower bound (2.5th percentile) estimate of the cumulative number averted (in 1000s) |
| Upper        | The upper bound (97.5th percentile) estimate of the cumulative number averted (in 1000s) |

<br /> 

***

<br /> 

