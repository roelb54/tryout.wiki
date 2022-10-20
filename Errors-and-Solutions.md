### Common Errors and Possible Solutions from Running the Model and Emulation

#### Updated 26.03.2021 RC

**_Please_ update with any new errors that you come across, even if you don't have solutions for them yet. Just so we can keep track of what's happened so far.**


***


A couple initial things to always check: 
* Are your file paths correct? 
* Are all necessary packages loaded in R (fst, here, git2r, getopt)?
* Are all output folders generated that are needed?
* Are all required files where they should be (target.csv, input.csv, XMLinput.xml)?
* Is there anything missing within each of those files that could be preventing it from running? (ex. blank cells instead of "NA" in the input.csv, missing or hi=lo target values in the target.csv)


***

**Errors without solutions (currently)**

```
Error in h(simpleError(msg, call)) :                                                                                                                                                            
  error in evaluating the argument 'x' in selecting a method for function 't': subscript out of bounds                                                                                          
Calls: setNames ... FUN -> <Anonymous> -> .f -> .handleSimpleError -> h                                                                                                                         
Execution halted
```


```
Error in set.paths(paths, mydir = "", countrycode = opts$countrycode,  :                                                                                                                        │
  unused argument (xmlrun = "run.xml")                                                                                                                                                          │
Execution halted
```

```
Error in rbind(deparse.level, ...) :                                                                                                                        │
  numbers of columns of arguments do not match                                                                                                              │
Calls: do.call -> rbind -> rbind                                                                                                                            │
Execution halted
```



```
FATAL [2021-02-12 01:23:12] Parameter space too small to be explored automatically. See output RData file.
```






***

**Errors:**

```
Error in sample.int(x, size, replace, prob) :
  cannot take a sample larger than the population when 'replace = FALSE'
Calls: generate_new_runs ... lapply -> FUN -> [ -> [.data.frame -> sample -> sample.int
In addition: There were 18 warnings (use warnings() to see them)
Execution halted
```

**Current Solution:** Restart AutoEmulate.R from the beginning, that seemed to work so far. 


***
Errors on local machine while using run.one.raw()

**Errors:**
```
>   params              = init.parameters(paths = paths)
Error in logger(level = "DEBUG", msg = "successful result of init.parameters()") : 
  unused arguments (level = "DEBUG", msg = "successful result of init.parameters()")


 params = init.parameters(paths = paths)
Error in cat(msg, file = file, sep = "", append = append) : 
  invalid connection
Called from: cat(msg, file = file, sep = "", append = append)
```

**Solution/Explanation:**

First issue was that there wasn't a "logs" folder, and the function to set up the logfile wasn't called. 

Second issue was that the function to set up the logfile wasn't run _after_ the paths were set up, so it wasn't directing to the correct location 

***

**Error:**

`Error: targets specified that are not in output, modify xml file
Called from: assert_that(sum(sel) == nrow(targets), msg = "targets specified that are not in output, modify xml file")`

**Solution/Explanation:**

The years specified in `<detailed.output years="2025:2050+0.5" age.group.lower.limits="0,15"/>` in the XMLinput file do not align with the years that the targets are specified for. (So in this case, the detailed output was being generated for years 2025+, but the majority of the targets in the target.csv are specified for 2019.)



***

**Errors:**

`FATAL [2021-02-09 14:47:36] Model run failed. Error in (function (cond) : error in evaluating the argument 'x' in selecting a method for function 't': not all hi > lo`

`Error in if (x[1] == x[2]) { : missing value where TRUE/FALSE needed `



**Solution:** 

Check the target.csv file - one of the targets may not be correct, may be missing, may be all = 0




***

**Error:**

There's an error that says something along the lines of `x and y values differ`.

**Solution:**

Check the incidence files (so the Vx1_vac_LL.txt etc.) and make sure the country code is correct


***

**Error:** 

`FATAL [2021-02-10 05:55:39] error when validating /n/home02/adeol/modelling/tbvax//countries/ZAF/parameters/XMLinput.xml : Element 'TB': This element is not expected. Expected is ( seeded.infection ).   ` 

**Solution:** 

Old version of XMLinput had the element of seeded.infections named "TB", but now it has been renamed "seeded.infection". Check the XMLinput and confirm that the element is named "seeded.infection" not "TB".  

Example. 
NEW FORMAT: 

```
<seeded.infections name="multiplier" value="0.8">
      <seeded.infection fraction="0.246"   age.from="0" age.thru="99" stage="Uc"/>   
      <seeded.infection fraction="0.0188"  age.from="0" age.thru="99" stage="Lf"/>  
      <seeded.infection fraction="0.198"   age.from="0" age.thru="99" stage="Ls"/>
      <seeded.infection fraction="0.00317" age.from="0" age.thru="99" stage="Ds"/>
      <seeded.infection fraction="0.00265" age.from="0" age.thru="99" stage="Dc"/>   
      <seeded.infection fraction="0.0484"  age.from="0" age.thru="99" stage="R"/>   
    </seeded.infections>

```

OLD FORMAT: 
```    
<seeded.infections name="multiplier" value="1.0">
        <TB fraction="0.246"   age.from="0" age.thru="99" stage="Uc"/>
        <TB fraction="0.0188"  age.from="0" age.thru="99" stage="Lf"/>
        <TB fraction="0.198"   age.from="0" age.thru="99" stage="Ls"/>
        <TB fraction="0.00317" age.from="0" age.thru="99" stage="Ds"/>
        <TB fraction="0.00265" age.from="0" age.thru="99" stage="Dc"/>
        <TB fraction="0.0484"  age.from="0" age.thru="99" stage="R"/>
    </seeded.infections>
```


***

**Error:**

`FATAL [2021-02-08 05:04:48] Model run failed. Error in (function (cond) : error in evaluating the argument 'x' in selecting a method for function 't': SES.stage age.group not found for parameter ep i.e. ep`

**Solution:** 

In the input.csv file, if there is a blank cell it needs to be = NA. Make sure this is the case


***
**Error:**

`FATAL [2021-02-08 19:34:24] Emulator training failed. Error in step(lm(formula = upper_form, data = full_scaled_data), scope = list(lower = lower_form, : AIC is -infinity for this model, so ‘step’ cannot proceed`

**Solution: (as of 09/02/2021)** 

The target checker may not be calculating age specific targets correctly. Check the RData file, results.list [ [ 1 ] ] will be the set of points used and the corresponding target values - see if there is anything strange i.e. if all child target values are = 0. 

A short term solution to this is to modify the XMLinput.xml back to have the detailed output generated for the age groups instead of single ages (switch to `<detailed.output years=“c(1900:1925, 1980:2050)+0.5” age.group.lower.limits=“0,15"/>`)
 