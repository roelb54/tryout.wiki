***

## Iterator - Concatenator


### Description
`run_param_set()` runs the model with the parameter values specified in params, and returns a list with the merged stocks and flows output.


### Usage
`run_param_set(model, cc, params, params_uid, vx_chars, vx_inc)`

### Arguments

| Argument      |  Description  |
| :-----------: | :-------------|
| `model`       | The environment where the model functions are loaded |
| `cc`          | ISO3 country code |
| `params`      | A row with parameter values |
| `params_uid`  | The uid associated with `params` |
| `vx_chars`    | Characteristics for the scenario being run |
| `vx_inc`      | Vector with vaccine incidence txt files for the scenario being run (required for intervention runs) |


### TBVax Functions explicitly referenced within run_param_set

1. set.paths

2. read.model.parameters

3. set.baseline.in.model.parameters

4. update.model.parameters

5. initialize.model.parameters

6. run.model

7. merge.stocks.and.flows

8. modelversion


***

## Initial requirements

### 1. Parameters (`params`)

A data table with each row = a parameter set

**Example.**

| countrycode | uid  | n_hit  | chi  | eta | j1A0  | j2A0 | j3A0 | j4A0 | kappa | muDc | muK | multiplier | pEhigh | phiS | pR | pT | rho | sageA15 | sigma | theta | zeta |
| :-----: |:-----: |:-----: |:-----: |:-------: |:------: |:-------: |:-------: |:-------: |:------: |:-----: |:-----: |:-----: |:------:|:-----: |:-----: |:------:|:-----: |:-----: |:-----: |:-----: |:-------: |
|IND| 0a0b1e4| 9| 0.1155140 | 0.7994981 | 0.6644272 | 0.89858926 | 0.6417965| 0.4913510| 0.04933628 | 0.1234981 | 0.015733619 | 0.2475590 | 0.3139514 | 0.04087114 | 0.6476119 | 0.0008622777 | 0.04024295 | 0.9367564 | 0.0006707620 | 0.09451568 | 1.297592 |
|IND | 1ad961c | 9 | 0.1968860 | 0.7774485 | 0.7481570 | 0.09727175 | 0.8932841 | 0.6531934 | 0.03042530 | 0.1690784 | 0.008002932 | 1.6957610 | 0.3003285 | 0.03444378 | 0.6616952 | 0.0011458327 | 0.03667888 | 0.8839643 | 0.0004266769 | 0.09077099 | 1.593184 |
 | IND | a723f9a | 9 | 0.1294482 | 0.8607543 | 0.1781612 | 0.70381742 | 0.6992710 | 0.8123370 | 0.09241050 | 0.1552813 | 0.006081385 | 1.7226619 | 0.2473689 | 0.03899056 | 0.6178550 | 0.0010373724 | 0.01896141 | 0.8151271 | 0.0005137464 | 0.10244820 | 1.377294  |


<br/>

### 2. Scenario Table (`vx_chars`)

A data.table with each row containing the characteristics for a scenario (baseline or intervention).


**Example.**

| scenario | subscenario | xml | prev | vac | runtype | ending | 
| :-----: |:-----: |:-----: |:-----: |:-------: |:-------: |:-----: |
| baseline| baseline | XMLinput.xml | NA | NA | baseline | baseline | baseline | baseline | NA | 
| pessimistic | pessimistic_low_LL  | XMLinputVx_ado_LL.xml  | data/ado_scaleup_low_prev.txt| data/ado_scaleup_low_vac.txt | PPI_Ado_LL_CS  | ado | 
| pessimistic | pessimistic_med_LL | XMLinputVx_ado_LL.xml | data/ado_scaleup_med_prev.txt | data/ado_scaleup_med_vac.txt | PPI_Ado_LL_CS  | ado |  
| pessimistic | pessimistic_high_LL | XMLinputVx_ado_LL.xml| data/ado_scaleup_high_prev.txt | data/ado_scaleup_high_vac.txt | PPI_Ado_LL_CS | ado | 


_where CS = Country-specific, LL = lifelong, Ado = adolescent, Adu = adult, Neo = neonatal/infant_

<br/>

***

