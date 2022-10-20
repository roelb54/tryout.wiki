run.one.abc()

## Description

This function is passed _to_ the `ABC_mcmc` function from the `easyABC` package. The function can be found [here](https://github.com/lshtm-tbmg/tbvax/blob/current/R/R_ABC/ABC_core.R).

## Usage

`run.one.abc(parameter_vector)`

## Arguments

`parameter_vector` : a simple numeric vector containing the _variable_ parameters for the TBVAX model, in the order expected by the TBVAX model.

## Details

This function takes in only one argument - that is a single vector of parameters. This argument is passed by the `ABC_mcmc` function in `easyABC`.

`run.one.abc()` then does the following:

1. Initialise the tbvax model.
2. Updates the variable parameters in the tbvax model using `parameter_vector`
3. Runs the tbvax model.
4. Checks the output of the tbvax model against targets using `get.target.hits()`.
5. Returns a target summary statistic to the `ABC_mcmc` function, depending on whether `parameter_vector` led to a model fit or not.

## Return value

The target summary statistic - which in the case of dichotomised output is either `1` or `0`.

**NOTE**: `run.one.abc` also has multiple side effects!

* It writes out parameter sets
* It keeps track of the maximum number of hits
* It logs output.