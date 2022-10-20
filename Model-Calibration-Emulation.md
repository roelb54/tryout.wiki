# Model Calibration using Emulation

`hmer` package with documentation: [link](https://github.com/Tandethsquire/hmer)

Details on diagnostics for emulation attempts: [link](./Diagnostics-For-Emulation-Results)

## AutoEmulate.R
The `AutoEmulate` code is designed to be run through command line or scripting. It connects with the main model to obtain model runs, from which it trains a set of emulators to propose points for a next set of runs using the `hmer` R package. The process is repeated until

a) The emulator uncertainty is negligible compared to the target uncertainty;

b) All of the parameter space has been ruled out as 'implausible' for a match to the targets;

c) It reaches a pre-determined number of 'waves'.

Assuming that you are in the top-level directory of the tbvax folder, usage on the command line is `<PATH-TO-RSCRIPT.exe> AutoEmulate.R -c <COUNTRY CODE> -n <NUMBER OF WAVES> -p <INPUT FILE> -x <XML FILE> -t <TARGETS FILE> -g <GENERATION ATTEMPTS>`. All but the `-c` flag are optional. The default arguments for the optional flags are as follows.
* `-n`: 10
* `-p`: `input.csv`
* `-x`: `XMLinput.xml`
* `-t`: `target.csv`
* `-g`: 3

### Note on Intermediate Targets
The model can accept `target.csv` files that have 'intermediate' targets; that is, targets that are used in calculations for other targets but should not be matched to. Such targets should be specified with a `-1` in the `err` column of `targets.csv`: *any such targets are removed from the list of targets matched to in the History Matching process*. For more details on the use of intermediate targets, see the model documentation.

### AutoEmulate Steps and Logging
#### Wave '0'
Before any emulation is attempted, prior information is collected (inputs, input ranges, targets, target ranges, ...) and a set of model runs are performed on a space-filling set of points. These points are examined for suitability, providing warnings if they could result in problems down the line.

**Possible Errors/Warnings**

- `Could not read in parameter and/or target csv files. Missing?` Check the countries/<COUNTRY>/parameters folder for `input.csv` and `target.csv` files, and ensure that they have the expected format. **(FATAL)**
- `Model runs failed. Check emulator log for failure reason` The model code has failed to generate the required runs. This could be incompatibility in schema, xml files, or misspecification of inputs or targets. Check a single run using `runcountry-from-RStudio.R` to reproduce and fix. **(FATAL)**
- `Target has interval length 0 (lo = hi). Changing to 10% bounds` A row of the target.csv file has the same value for `lo` and `hi`, suggesting a zero -length interval to match to. This is automatically handled in the rare instances where it occurs. *(WARN)*
- `Outlier detected in output <OUTPUT NAME> - proceed with caution and check this output in the event of failures` No action required: frequently an outlier has little impact on the emulator training. However, if problems occur down the line (i.e. the target cannot be emulated), it could be an outlier with high leverage. *(WARN)*
- `All output values for target <OUTPUT NAME> are under/overestimates. This may suggest model inadequacy` If, for a given output, no model runs are in the target interval, and if all are either over- or underestimates, this could be indicative that the model is consistently over- or underestimating the target, and a match can never be obtained. *(WARN)*

### Emulator Training

The model runs are split into training and validation sets. A proposal univariate emulator is trained to each of the outputs of the model using `emulator_from_data`, giving a representation of global trends in the data. After the prior emulator is determined, each emulator is adjusted to local variations of the model runs using a Bayes Linear update.

**Possible Errors/Warnings**

- `Emulator training failed - perhaps due to anomalous model point(s). Check diagnostics by hand` This is the counterpart to the Outlier error above. A `failure.RData` file is generated, and the model runs should be checked carefully. **(FATAL)**
- `One or more emulated outputs have no dependence on parameters. These outputs will not be emulated at this wave` An emulator with only a constant term is another suggestion of something weird happening with the model runs. Proceed as above if this output cannot be emulated at multiple waves. *(WARN)*

### Emulator Diagnostics

The remaining half of the model runs are used to validate the model. Diagnostics are performed to ensure the emulators are robust. Any emulators at this stage that are deemed unsuitable are, depending on the nature of their failure, modified or dropped from this wave.

**Possible Errors/Warnings**
- `All emulators failed diagnostics` Nothing can be emulated at this wave. The reasons for this can be a variety of things: an analysis of the `failure.RData` file is required. **(FATAL)**
- `Emulator for output <OUTPUT NAME> does not pass comparison diagnostics. The output will not be matched to at this wave.` Similar to the 'constant emulator' warning previously. Not an issue in and of itself, but if the same output cannot be matched to over multiple waves it warrants closer inspection. *(WARN)*

### New Point Generation

The diagnostically-sound emulators are used to propose points for the next wave. The process is as follows: for a given point x, each emulator computes an implausibility value I(x) which codifies how likely x is to give rise to a match to that output. The larger I(x), the less likely the point is to be unsuitable. We define a cutoff c to retain points that satisfy I(x)<c. For multiple outputs, we consider nth maximum implausibility: i.e. the nth-largest of the I(x) values across all the targets. In the `AutoEmulate.R` code, we start at cutoff 3 and maximum implausibility; if we cannot generate points at this cutoff we move to cutoff 4, then 5, then 6. If this fails, we try cutoff 6 and 2nd maximum implausibility.

If this still fails, and the `-g` argument is greater than 1, the point generation process will restart and try again. It will do this as many times as the `-g` flag indicates.

**Possible Errors/Warnings**
- `Point generation failed: <ERROR>` A catch-all for if something strange happens in the process of generating points. This, more often than not, will be an unexpected error that should be relayed to Andrew Iskauskas. **(FATAL)**
- `Parameter space too small to be explored` *Before* putting such a country back onto the cluster, it's worthwhile considering the ranges of the input parameters to see if they truly represent the most permissive bounds that can be put on the parameters, and checking the target values and ranges for errors. **(FATAL)**
- `Can't generate points at implausibility cutoff <CUTOFF>` Simply an indication of the state of play for a given point generation attempt. *(WARN)*
- `Higher implausibility still not generating points. Allowing for one target to be missed` As above, an indication that the code has moved to the least restrictive point generation attempt. *(WARN)*
- `No points proposed by emulators (failure at wave 1) - no diagnostic plots produced.` This is a specific situation where no points can be proposed at the very first wave. In this case, the usual posterior plots produced on a failed wave are not produced, as there is no meaningful information to plot. This message simply indicates that one should not expect diagnostic plots to have been produced in the output folder. 

### Finally

If the emulators can generate a new set of proposal points, these are put back into the model code to obtain the next set of model runs (again, this can throw an error for the same reasons as the wave 0 runs mentioned above). The process can then repeat from Emulator Training to generate the next set of emulators and runs.

## Output From AutoEmulate

The outputs and output type depends on the stopping reason and status of the emulation.

**Waves completed**

The `output` folder for the country will contain csvs, one for each wave, with each row corresponding to a proposed parameter set. The columns are as follows:

- Input parameter values: this includes the non-varying parameters (taken from `input.csv`)
- Output values: the targets matched to
- Output hits: whether or not the target was hit (one for each target, either `TRUE` or `FALSE`)
- `nhits`: the total number of hits (which can be deduced from the number of `TRUE` values in the previous columns)

The csvs are named with the convention `<RUNID_TS>wave<WAVENUMBER>.csv`.

There will also be a csv file named `<RUNID_TS>_inputPoints.csv` containing only parameter sets matching all targets, if there are any. If there are no parameter sets matching all targets,  `<RUNID_TS>_inputPoints.csv` will contain all parameter sets from the last wave.

**Waves failed**

The `output` folder will contain csvs up to the current wave of emulation, in the form described above, a failure RData file containing the R objects at the failure point, and a set of plots. The key objects in the RData file are

- `results.list`: The set of proposed points at each wave
- `emulators.list`: The trained emulators from all waves
- `targets.list`: The corresponding targets for each emulator.

*Note that `targets.list` is not the same as `em.targets`*: `targets.list` is of the same length as `emulators.list`, approximately (number of targets)*(number of waves), and ordered in the same way.

The plots can allow diagnosis of problems in the emulation or model - for more details, see [here](./Diagnostics-For-Emulation-Results).

**Waves still going**

The `output` folder will contain csvs up to the current wave of emulation, along with a backup RData file. The structure of these is the same as the equivalent objects in the failure case.