## Notes on storing output data for TB Vx project


### Issue

* a single baseline model run (with output by single year age groups) amounts to 160 MB (compressed)
* 5 intervention runs amount to 2 GB (compressed)
* moving these amounts of data can be slow
* storing large amounts of these data requires large (and expensive?) storage space

### Note

* this detailed output is only required for economic analyses ; reducing the number of age groups to e.g. two could reduce the output data by a factor 50

### Simple solutions

* generating the output where it is processed reduces the time for moving data
* regenerating the output whenever it is needed [which requires careful administration of input, model version, software, etc ; note that we decided against this option]

### Prerequisites

Before deciding on the technologies for storing data, it is important to discuss the requirements for reproducibility.

The output of a simulation run will depend on:

* model version
* software and hardware used to run the model (R package versions, R version, operating system, hardware)
* model specification (XML input file)
* modified parameters (parameters file i.e. input.csv and actual parameter values when emulator / ABC / optimization is used) i.e. an updated XML input file
* data
   + demographics
   + mortality
   + contact matrices
   + other data files: HIV incidence, ART 'incidence', Vx 'incidence'
   + for an intervention run: the output of the baseline i.e. the adjustments made to the population to fit demography 
* only for emulation / ABC / optimization: chance or the seed of the R random number generator

In addition to the dependencies mentioned above, it would be wise to add documentation to each set of simulation runs to e.g. express the intent of running a specific set of simulations. 

### **Main question**

In my opinion, it is much more important to design a system that ensures reproducibility than to just look for more storage.

Such a system could be a database schema or a combination of a database schema (e.g. for output files) and additional data files in combination with a directory structure to create data sets (as supported by e.g. Parquet).

### **TO DO**

1. Design a system that will ensure reproducibility of simulation results

2. Decide on a standard format for output files ; preferably Parquet (using Apache Arrow thru the R library arrow) as this is fit for purpose and supported by Google BigQuery


### Comparing .fst, .parquet and .txt output performance and size

The time and the size of the ouput of running a model simulation with 20 years of output of single year age groups was compared.
The compress argument of write.fst() was set to 100 and the nr_of_threads argument of threads_fst() was set to 1.


#### Performance

function               |  fst  | parquet |  txt
---------------------- | ------ | -------- | ------
run.model              | 15.1 s |  15.9 s  | 15.3 s
get.target.hits        |  9.8 s |   9.9 s  |  9.9 s
write.stocks.and.flows |  2.2 s |  25.4 s  | 56.1 s


#### Size 
output    | fst | parquet | txt
--------------------- | ----- | ------- | -----
flows    | 44 MB | 16 MB |  468 MB
stocks   | 4 MB | 3 MB | 24 MB
hits     | 4 KB | 13 KB | 4 KB

In summary
* **fst** reduces output size by a factor **10** (from 500 to 50 MB) 
* **parquet** reduces output size by a factor **25** (from 500 to 20 MB)