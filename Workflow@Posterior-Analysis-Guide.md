## Instructions for Posterior Analysis Pipeline

The Posterior Analysis Pipeline has two steps: a data cleaning step, which takes the data and puts it in the format required by the plotting system, and a plot generation step, which takes this transformed data and produces the posterior plots.

### Data cleaning step

There are two separate data cleaning codes below: a generic one and a HME-specific one. The **generic code** works with **a single csv file containing parameter sets** for a given country (note that it does not matter if such parameter sets come from ABC, from optimisation, from HME, or anywhere else). The **HME-specific code** works instead with a **set of csv files** for a given country, i.e. a csv file for each wave completed by HME. The HME-specific code should be used only when we are interested in the progression of the posterior distribution wave after wave. 

#### Data cleaning step - generic code

The function master_generic needs
*  csvpath: the path to a csv file containing AT LEAST the following columns: one for each parameter (named as in `ranges`), 
the number of targets hit (named "nhits"), and the uid (named "uid") 
*  cc: the countrycode
*  name_ranges: a vector with the names of the varying parameters. These must coincide with the names in the csv files.
*  number_targets: how many targets there are in total
*  output.location: the output of the master_generic function will be put in the folder output.location/cc. Output.location should correspond to "tbvax-plot/assets/countries" and a folder `cc` must be present inside it

and produces an fst file `master` which 
* contains only parameter sets meeting all targets 
* has the following columns: one for each varying parameter (named as in the `name_ranges`), "uid", "iso".

```r
master_generic <- function(csvpath, cc, name_ranges, number_targets, output.location) {
  # Read in the csv file
  master <- read.csv(csvpath)
  # Add a column containing the countrycode
  master$iso <- cc
  # Convert master into a data.table
  setDT(master)
  # Get names of columns to keep
  retained_columns <- c("uid", "iso", names_ranges, "nhits")
  # Subset columns
  master <- master[, .SD, .SDcols = retained_columns]
  # Select only points hitting all targets
  master <- master[master$nhits == number_targets,]
  master$nhits <- NULL
  master$WaveNumber <- -1
  # Create "master_gen" fst file with posterior points meeting all targets and put it in output.location/cc
  write_fst(master, path = paste0(output.location,"/", cc, "/master.fst"))
}
```

#### Data cleaning step - HME-specific code

AutoEmulatev4.R produces a csv file for each completed wave, and the name of each of these csv files contains "wave#" where # is the number of the relative wave. If we are interested in getting posterior plots just for one of these waves, we can use the generic code above. If instead we want to see how the distribution of points evolved wave after wave, we need to use the HME-specific code below. 

The HME-specific code is divided in two functions: `results.list_from_HME` and `master_HME_specific`.

`results.list_from_HME` is a function that converts the various csv files that AutoEmulatev4 produces (one per wave) into a list of dataframes. More specifically: `results.list_from_HME` needs 
* `data.location`: the location of a folder containing the various csv files created by Autoemulate for a country (one per wave) 
* `name_ranges`: a vector with the names of the ranges, as given in the `ranges` object 
* `name_targets`: a vector with the names of the targets, as given in the `target.bounds` object 
and creates a named list `results.list` of dataframes: a dataframe for each wave, named exactly as the csv files that contains that wave. 
Each dataframe has a column for each varying parameter (for the relative wave), named as in `name_ranges`, a column "nhits" and a column "uid".

```r
results.list_from_HME <- function(data.location, name_ranges, name_targets){
  rdfiles <- list.files(data.location, pattern= "wave")
  sort(rdfiles)
  results.list <- list()
  for (i in 1:length(rdfiles)){
    list_item_name <- rdfiles[[i]]
    results.list[[list_item_name]] <- read.csv(paste0(data.location, "/", rdfiles[i]))
    results.list[[list_item_name]] <- results.list[[list_item_name]][, colnames(results.list[[i]]) %in% c(name_ranges, "uid", "nhits")]
  }
}
```

`master_HME_specific` is a function that takes `results.list`, i.e. the output of `results.list_from_HME`, and transforms it into an fst file `master_HME` that can then be used to obtain the posterior plots. More specifically: `master_HME_specific` needs
*  a named list `results.list` containing a dataframe for each wave. The name of each element is the name of the csv file 
containing the relative wave. Each row in the ith element of results.list corresponds to a point in wave i. 
The columns are: parameters that vary in the calibration process, "uid" and "nhits".
*  `cc`: the countrycode 
* `number_targets`: how many targets there are in total
* `name_ranges`: a vector with the names of the ranges, as given in the `ranges` object 
* `output.location`, so that the output `master_HME` will be put into the folder `output.location/cc`.

`master_HME_specific` produces  an fst file `master` which 
* contains only parameter sets meeting all targets 
* has the following columns: one for each varying parameter (named as in the `name_ranges`), "uid", "iso", "WaveNumber", to indicate the wave to which a row belongs.

```r
master_HME_specific <- function(results.list, cc, number_targets, name_ranges, output.location) {
  # To each data.frame in results.list add a column containing the countrycode of the # country in consideration
  for (i in names(results.list)){
    results.list[[i]]$iso <- cc
  }
  # Convert each item of result.list into a data.table, in place
  lapply(results.list, setDT)
  # To each data.table in results list, add a column indicating the wave number
  for (i in names(results.list)) {
    results.list[[i]]$WaveNumber = as.numeric(sub(".*wave(\\d+).csv$", "\\1", i))
  }
  # Combine all constituent data.tables into a master table
  master_results <- rbindlist(results.list)
  # Get names of columns to keep
  retained_columns <- c("uid", "iso", name_ranges, "nhits", "WaveNumber")
  # Subset columns
  master_results <- master_results[, .SD, .SDcols = retained_columns]
  # Select only points hitting all targets
  master_results <- master_results[master_results$nhits == number_targets,]
  master_results$nhits <- NULL
  # Create "master_results" fst file with posterior points from all waves and put it
  # in the same location where concatenated_ouptut lives
  write_fst(master_results, path = paste0(output.location,"/", cc, "/master.fst"))
}
```

### Plot generation step 

After the above is done, put `master.fst` in `tbvax_plot/assets/countries/ISO3`. Then open _drake.R (in tbvax-plot), open posterior_analysis_entry.R (which is inside the R folder). You can either plot one country by setting for example

```r
clist <- "ALB"
```

or multiple countries by having a clist file (as usual) with the list of countrycodes to run (in this case comment the

```r
clist <- "ALB"
```

and uncomment

```r
# clist <- readLines("assets/clist.txt")
```

In `switch_list` you can put to `FALSE` whatever type of plot you do not want to get.

To produce the posterior plots you need to run `posterior_analysis_entry.R`. The posterior plots will be put in the folder `tbvax-plot/assets/countries/cc/output/posteriors`.

### Description of posterior plots
There are 4 posterior plots:

#### Density Plot

![Density plot](assets/dens_lw-1.png))

* it shows the density of the points fitting all targets, parameter by parameter. If the HME-specific code is used, this plot refers to the points in the last wave. 

#### All waves density plot

![All waves density plot](assets/dens_mw-1.png)

* If the generic code is used, this is the same as the previous plot. If the HME-specific code is used, this plot shows the density of the points fitting all targets in each wave, parameter by parameter. Lighter colours represent earlier waves.

#### Correlation matrix

![Correlation matrix](assets/lw_cmplot-1.png)

* it shows the correlation between each pair of parameters for the points fitting all targets. If the HME-specific code is used, this plot refers to the points in the last wave. 

#### Scatter plot matrix

![Scatter plot matrix](assets/lw_scatmat-1.png)

* for each pair of parameters, it shows a scatterplot of the points fitting all targets.  If the HME-specific code is used, this plot refers to the points in the last wave. 
