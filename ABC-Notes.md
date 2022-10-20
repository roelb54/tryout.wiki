### Notes for Running ABC: locally and on the cluster

**Last updated 13 April 2021 RC**


***


**File Hierarchy:**

1. `ABC_clusterjob.sh` or `ABC_clusterjob_harvard.sh`: The shell script for initializing ABC on the cluster

2. `ABC_controller.R` or `ABC_controller_harvard.R`: The R script that is called by `ABC_clusterjob.sh`. This sets up everything.

3. `ABC_core.R`: The ABC wrapper for the model. Called by `ABC_controller.R` or `ABC_controller_harvard.R`. 

Need to have this folder as well: `R_ABC`




***

**Additional Requirements**

**1. mcmc_seeds**

As we are using ABC with a starting seed (i.e. a set of parameter combinations), we need to be able to load in these parameter values.

Within the country folder, a new folder needs to be created called `mcmc_seeds`. This will contain a csv called `ISO3_input_seeds.csv`. (with ISO3 corresponding to the specific country code)

`ISO3_input_seeds.csv` will be similar to inputPoints.fst. It must have the unique id (called "uid") as the first column, a column with the number of hits each parameter set leads to (called "n_hit") and then the parameters in _**alphabetical order**_ as subsequent columns.

Each row will correspond to a particular combination of parameters. 

Use `MCMCseeds.R` as a guide to create these files for each country. 

https://github.com/lshtm-tbmg/tbvax/blob/RC/x.archived_scripts/MCMCseeds.R

<br/>

**2. XMLinput modifications**

_Simulation years_: Change the simulation years to be from 1900 to 2020 in order to reduce the amount of simulation time.

_Output years_: Change the detailed output years to only be the years for the targets: 2019.5 (LMIC countries). 

`<detailed.output years="c(1980:2050)+0.5" age.group.lower.limits="0,15"/>`

to 

`<detailed.output years="2019.5" age.group.lower.limits="0,15"/>`


_5 year age groups_: Instead of running as single years, switch to running the model with 5 year age groups, which will drastically speed it up while doing ABC. This involves changing:

` <ages lower.limits="c(0:80,90)"/>`

to

` <ages lower.limits="5*(0:15)"/>`

<br/>

**3. CSV with country codes**

Just like with running emulation, we need to have a csv with the three columns with Country, CountryCode, and Number. But you need to have the country code repeated for the number of times you want to run it for each country. (Check my LMIC_abc.csv for an example!)

***

**Logging**

These are the four logs to check for any errors with ABC running. The types of logs/information about the job that will be produced when running ABC on the cluster are:

**1.  run logs** (located in `runlogs/jobname/(RUNID_TS)_jobname_(SGE_TASK_ID)_CountryCode_RUNLOG.log`)
- Will give information about the job starting and stopping

**2.  console output** (located in `console_output/jobname/(RUNID_TS)_jobname_(SGE_TASK_ID)_CountryCode_CO.log`)
- Will give the output from the R script as it's running

**3. log files** (located in `tbvax/countries/CountryCode/logs/`)
- Two different log files per job: the ABC log file (`(RUNID_TS)_jobname_(SGE_TASK_ID)_CountryCode_abc.log`) and the model log file (`(RUNID_TS)_jobname_(SGE_TASK_ID)_CountryCode_model.log`)




