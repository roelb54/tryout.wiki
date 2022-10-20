## Which targets were hit

Functions to identify which of the calibration targets were hit by the runs in a calibration method (emulation or ABC). Use these functions to create the tables which show the number of hits by target by country. Uses the tbvax-plot repository.

***

### Description
`hits_disaggregated()` subsets a data.table to include only the True/False target hits columns, the uid, countrycode and wave from the output csv for one country. See [here](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/Run_WhichTargetHit.R) for an example of how to use. 


### Usage
`hits_diaggregated(op_wave)`


### Arguments
 `op_wave` = The csv output from emulation for a single wave


### Output

A data.table with only the True/False target hits columns, the uid, countrycode, and wave number from the output csv for one country.


***

### Description
`hits_combined()` takes a data.table processed by `hits_disaggregated()` and sums the number of hits of each target either by wave or overall.
See [here](https://github.com/lshtm-tbmg/tbvax-plot/blob/workflow/Run_WhichTargetHit.R) for an example of how to use. 

### Usage
`hits_combined(op_disaggregated, bywave = FALSE)`

### Arguments

| Argument      |  Description  |
| :-----------: | :-------------|
| `op_disaggregated` | A data.table which only includes: the unique identifier (`uid`), the IS03 country code (`cc`), the wave number from emulation (`wave`) and the True/False targets hits columns |
| `bywave`     | Whether you want the number of hits to be combined by wave (`bywave = TRUE`) or overall (`bywave = FALSE`) |


### Output
Generates a data.table which either has:
1. if bywave = FALSE: 
- One row with the number of hits of each target 
2. if bywave = TRUE:
- As many rows as waves with the number of hits of each target for that wave



***