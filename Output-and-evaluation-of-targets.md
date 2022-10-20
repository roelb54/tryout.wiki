# Overview

Here, we briefly describe and document the evaluation of output versus predefined targets.

The main model output consists of 
* stocks: the number of people in a state defined by VXa, SES, RISK, HIV and TB stage) and
* flows: the number of people moving into a new state or out of the current state per year; inflows are positive and outflows are negative

The model output is compared with predefined targets which are provided in a .csv file with a single target per row.

Each target is defined by **country code**, **year**, a numerator (**x**) and a denominator (**y**).

Both numerator and denominator are defined by 
* **VXa**, **SES**, **RISK**, **HIV** and **TB** stage (each either 'all' or a comma separated list of stages)
* a **type** (stock, inflow or outflow) and a **cause** (NA for stocks, and for flows: **Tm** for transmission, **Xi** for incidence, **[VXa|HIV|TB]p** for progression, **[VXa|HIV|TB]Tr_** followed by the name of the treatment matrix for treatment (from the XML)
* **fn** defines the operation applied to **x** and **y** (x/y for a ratio, 1e5*x/y for incidence per 100K per year)
* **age_from** and **age_thru** denote the age group 
* **value**, **lo**, and **hi** denote the target value and lower and upper bounds

### Example
country	| year | xVXa	| xSES | xRISK | xHIV	| xTB	| xtype | xcause | yVXa	| ySES | yRISK | yHIV |	yTB	| ytype	| ycause | fn	| age_from | age_thru | value | lo | hi | err | name | type
------- | ---- | ---- | ---- | ----- | ---- | --- | ----- | ------ | ---- | ---- | ----- | ---- | --- | ----- | ------ | -- | -------- | -------- | ----- | -- | -- | --- | ---- | ----
ZAF	| 2019.5 | all | all | all | all | Ds | inflow | Tm,TBp,TBtr_LfLsRDs | all | all | all | all | all | stock | NA | 1e5*x/y | 0 | 99 | 615 | 427 | 835 | 204 | TB_inci_0_99 | inci
ZAF	| 2019.5 | all | all | all | HIVdead | all | inflow | HIVp,HIVtr_HIVARTdead | all | all | all | all | all | stock | NA | 1e5*x/y | 15 | 99 | 1 | 0 | 2 | -1 | HIV_deaths_15_99 | inci
ZAF | 2019.5 | all | all | all | all | TBHIVdead | inflow | TBp,TBtr_died | all | all | all | all | all | stock | NA | 1e5*x/y | 15 | 99 | 1 | 0 | 2 | -1 | TBHIV_deaths_15_99 | inci
ZAF	| 2019.5 | | | | | | HIV_deaths_15_99 | | | | | | | TBHIV_deaths_15_99 | | x+y | 15 | 99 | 100 | 50 | 150 | 50 | HIVplusTBHIVdeahts_15_99 | inci

In the example above, row 1 defines a standard target:
* the **inflow** into the **Ds** TB state due to TB transmission (**Tm**), TB progression (**TBp**) or the TB treatment (**TBtr**) with treatment matrix name **LfLsRDs** per 100,000 alive population in the age group 0 thru 99
 
Row 4 defines a combined target i.e. the sum of the two targets defined in rows 2 and 3:
* for a combined target, the target names are entered in the **xtype**, **xcause**, **ytype** and **ycause** columns whereas the operation (in this case the sum x+y) is entered in the **fn** column ; the variables available in the **fn** are **x**, **a**, **y** and **b** for the target names referred to in the **xtype**, **xcause**, **ytype** and **ycause** columns, respectively.

Entering -1 in the **err** column (rows 2 and 3 in the example) causes the targets defined in those rows to be used as intermediate targets (as a source for combined targets). Intermediate targets do not appear in the output (both the output$hits element and the [hits].txt file) unless the option exclude.intermediates equals F.

# Code
## get.target.hits()
The function **get.target.hits(output=NULL,model.params=NULL,exclude.intermediates=T)** [in TBVx-hi-level-fncs-v#.R] takes as **_arguments_**:
* **output**: the output from the run() function 
* **model.params**: model parameters e.g. (assuming the name of the model environment is 'model') the result of calling model$read.model.parameters(model$paths)
* **exclude.intermediates**: an option that if F causes the intermediate targets to be included in the output

and **_returns_**:
a data frame which is identical to targets.csv though with four additional columns:
* **model** : the value produced by the model run
* **fit** : T if the value is within the bounds of the target (i.e. beteen lo and hi), else returns F
* **residuals** : (value - mean)
* **weighted_residuals** : (value - mean)/err

The implementation of get.target.hits():

`get.target.hits = function(output=NULL,model.params=NULL,exclude.intermediates=T){`

  `assert_that(!is.null(model.params),msg="model.params should not be NULL when evaluating targets")`

  `if (!is.na(model.params$paths$targets)){`

    `targets     = read.targets(model.params$paths$targets)`

    `hits        = eval.output.vs.targets(output,targets,model.params, exclude.intermediates)`

    `output$hits = cbind(country=model.params$run.params$countrycode,hits)`

  `}`

  `output`

`}`



The function **get.target.hits()** uses the following functions [from TBVx-output-query-fncs-v#.R]:

* eval.output.vs.targets(output,targets,p=NULL,exclude.intermediates=T)
* calc.targets(z,targets,p=NULL)
* calc.flow(z,target,p=NULL)
* calc.stock(z,target)
* exclude.dead(z)
* read.targets(fname)
* query.from.target(target=NA)

## eval.output.vs.targets()
The function **eval.output.vs.targets**(output,targets,p=NULL,exclude.intermediates=T) takes as **_arguments_**:
* **output**: the output from the run() function 
* **targets**: a data frame resulting from reading the target.csv
* **p**: an R environment with parameters (the result of calling model$read.model.parameters(model$paths))
* **exclude.intermediates**: an option that if F causes the intermediate targets to be included in the output

and **_returns_** a data frame which is identical to targets.csv with four additional columns (see get.target.hits() function) and additional rows with intermediate targets if the option exclude.intermediates equals F.
In essence, eval.output.vs.targets does little more than a couple of checks and then calls the **calc.targets()** function.

## calc.targets()
The function **calc.targets**(z,targets,p=NULL) takes as **_arguments_**:
* **z**: the output from the run() function 
* **targets**: the targets data frame resulting from reading the target.csv
* **p**: an R environment with parameters (the result of calling model$read.model.parameters(model$paths))

and **_returns_** a data frame which is identical to targets.csv with four additional columns (see get.target.hits() function)

The function calc.targets():
* interprets the targets data frame and 
* for each row calls calc.flow() and calc.stock() (if applicable) to 
* calculate the **x** and **y** values (see description of targets above), 
* apply the function **fn**, and 
* calculates **residuals**, **weighted_residuals** and evaluates **fit** to T or F.

## calc.flow()
The function calc.flow(z,target,p=NULL) takes as **_arguments_**:
* **z**: the data table output$flows (where output is the results of the run() function)
* **target**: a subset of a single row of the target i.e. either the x (numerator) or y (denominator) of the target
* **p**: an R environment with parameters (the result of calling model$read.model.parameters(model$paths))

and **_returns_** a value resulting from evaluating a query expression on the output$flows data table ; 

the query expression is generated by calling the query.from.target() function.


## calc.stock()
The function calc.stock(z,target,p=NULL) takes as **_arguments_**:
* **z**: the data table output$stocks (where output is the results of the run() function)
* **target**: a subset of a single row of the target i.e. either the x (numerator) or y (denominator) of the target
* **p**: an R environment with parameters (the result of calling model$read.model.parameters(model$paths))

and **_returns_** a value resulting from evaluating a query expression on the output$stocks data table ; 

the query expression is generated by calling the query.from.target() function.

## query.from.target()

The function query.from.target(target=NA) takes as **_argument_**:
* **target**: an 8-element [year, VXa, SES, RISK, HIV, TB, age_from, age_thru] subset of a single row of the target i.e. either the x (numerator) or y (denominator) of the target 

and **_returns_** a string to be used as (part of) the query that will be evaluated with the output$stocks or output$flows data table

## exclude.dead()
The function exclude.dead(z) takes as **_argument_**:
* **z**: a data table or data frame

and **_returns_** that data table or data frame without the rows for which either the TB, HIV or RISK stage name ends with "dead" 


## read.targets()
The function read.targets(fname) takes as **_argument_**:
* **fname**: the filename of a .csv with targets 

and **_returns_** a data frame with targets (see description of the get.targets.hit() function)
