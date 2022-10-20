## Emulation on LSHTM Cluster

Last updated 01.03.2021 RC

***

Cluster scripts located [here](https://github.com/lshtm-tbmg/tbvax/tree/RC/cluster_scripts/lshtm)


***

`run_10w_em.sh`

```
#!/bin/bash
#$ -cwd -V
#$ -q long.q
#$ -m beas
#$ -M rebecca.clark@lshtm.ac.uk
#$ -N em_10w
#$ -l mem_free=4G,h_vmem=4G
#$ -R y
#$ -j y
#$ -o /home/lsh1804462/clusteroe/ ##where the console output goes, have to create these folders independently
#$ -t 1-68
cd "$HOME"/tbvax
module load 'R/4.0.3'
CCODE=$(awk -v VAR="${SGE_TASK_ID}" 'BEGIN {FS=","}; NR==(VAR+1) {print $2};' countries/LMIC_nonHIV.csv)
export CCODE
Rscript AutoEmulate.R -c "${CCODE}" -n 10
```


 **-q**: what queue to submit to (long.q or short.q).
  
 **-N**: the name of the job (feel free to change this).  

 **-l**: how much memory requested.  

 **-o**: where to put the console output -> note that you have to make sure the folders are created (lsh1804462 is my (RC) LSHTM id, so yours will be unique).  

**-t**: this is where you specify how many countries / nodes you want.  
Unlike the Harvard cluster, the number of nodes / countries to run is specified _within_ the shell script. 


***


Within the script:

`CCODE=$(awk -v VAR="${SGE_TASK_ID}" 'BEGIN {FS=","}; NR==(VAR+1) {print $2};' countries/LMIC_nonHIV.csv)`
* What this is doing is opening up the csv with the list of countries, and based on the task id (the t value) is looking at the country code that corresponds to that row
* Ex. t = 5, will look at row 6 (because header = row 1) and then will extract the country code and assigned to the variable CCODE

`countries/LMIC_nonHIV.csv`: change this to the file path for wherever your csv with the list of countries lives


**-n**: the number of waves of emulation



***

The command to submit is

`qsub run_10w_em.sh`

*** 

# TBVAX: Working with the cluster - notes and tasks

# NOTE: SOME OF THE DETAILS HERE ARE OUTDATED (12.02.2021)


## General points

The basic aim should be to move results off the cluster as soon as the relevant job is done and perform analysis locally on your own computer.
The cluster head node is deliberately restrictive in the amount of computing power it allocates you, to discourage people from using it to do analysis.

## Summary of recommended things to do:

1. Learn the basic syntax of the shell script (below) to submit jobs to the cluster
2. Learn the basic commands to interact with the cluster:
  - `qsub your_job_script.sh` - submit job
  - `qdel your_job_name` - delete job
  - `qstat` - look at the status of your jobs
2. Get access to the cluster on the command line ("the shell").
3. Get access to the cluster through a graphical program, e.g. [CyberDuck](https://cyberduck.io/), to easily access and move files off the cluster on to your machine.
4. Learn basic commands on the command line/shell:
  - `zip` : so you can zip up all your files before moving them
  - `cd` : change directory (folder)
  - `mkdir` : make a directory
  - `rm` : irreversibly delete a file
  - `ls` : list files in a folder

## Step 1: Get access to the HPC 

Use the pryor to get access (via ssh) to the HPC from outside LSHTM:

```sh
$ ssh username@pryor.lshtm.ac.uk
```
You should have set up the ssh key pair without password (instructions see 'to join' in the [LSHTM HPC](http://wiki.lshtm.ac.uk/hpc/index.php5/Accessing_the_Cluster) webpage).

Then login to the LSHTM HPC using your lshtm password:

```sh
$ ssh username@hpclogin.lshtm.ac.uk
```
For windows it might be slightly different as described here under 'SSH' heading [LSHTM HPC](http://wiki.lshtm.ac.uk/hpc/index.php5/Accessing_the_Cluster)

## Step 2: Set up a mechanism to get files on and off the cluster and move file to cluster

Do this once signed into the cluster headnode ("comp25"). 

For mac, OXSFUSE (download sshfs and fuse for mac - [OXSFUSE](https://osxfuse.github.io/)), for windows use LSHTM HPC recommended and follow instructions 'moving files to cluster' [LSHTM HPC](http://wiki.lshtm.ac.uk/hpc/index.php5/Accessing_the_Cluster)

This creates a drive or 'window' to your folder in the headnode of the cluster. 

```sh
$ cd $HOME
$ mkdir HPC
$ sshfs username@hpclogin.lshtm.ac.uk:/home/username HPC
```
Your HPC drive (which contain the folders on your headnode) should now be mounted on /Users/username/HPC (or equivalent for Windows). 

You can now copy over your folder (with the data, R code, shell scripts etc.) - i.e. the tbvax folder. Alternatively, link your github (using another ssh key pair) to this folder through the command line following the steps given here: (https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) and (https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html)

## Step 3: Set up initial R packages

Here you will install packages in R from the headnode, where R will then build and maintain a folder in the mounted drive.  

```sh
$ module load R/4.0.3
$ R
$ install.packages('packagename', repos="http://cran.ma.imperial.ac.uk/", dependencies = TRUE)
```
You'll get a warning message - ignore it and say 'yes' to the next two questions asking if you'd like to add the package to your personal drive. 

## Step 4: run the code on the headnode once 

i.e. this is not a job - a job tells the headnode that you want the below done on the wider cluster (we will do this in the next step). 

1. Once you've moved the files you need (or pulled from git) into the HPC folder, change the directory:

```sh
$ cd HPC/tbvax
```

2. then run the shell script .sh (for mac) or .bat (for windows) file as you would on your local drive to run the model (note R in Rscript is upper case)

```sh
$ Rscript run-batch_v2.R........ etc. 
```

## Step 5: Running a job on the (LSHTM) cluster

**What is a job?**

A job is a defined piece of work you ask the cluster to do. It can be:
- one task - e.g. run the model once, using a single parameter set (not a great use of a cluster, unless your model takes hours-days to run)
- or many tasks, e.g. run the model using 1000 different parameter sets, where for each parameter set, you simulate without vaccine, with vaccine A, vaccine B, vaccine A+B, at various efficacies, etc (although in total the model would run maybe hundreds of thousands of times, in practice you have **1000** separate processes, one for each parameter set per node/cpu, running in parallel). Even though there are 1000 separate processes, it is still one _job_.

Running a job on the LSHTM cluster requires:

1. **A shell script** (file ending in .sh or .bat extension)
2. **An R script**, which is actual code you want to run

- The shell script has two purposes:
  - It specifies the actual command you want to run on the nodes: in your case, this is a command to R, pointing it at the R script in question:

```sh
R CMD BATCH your_R_script.R
```

which is the same as 

```sh
Rscript your_R_script.R
```

  - It specifies various parameters for the HPC job, in particular
    - Which queue you want to put the job on (tiny, short, long or parallel). The T/S/L represent different run-times for your jobs.
    - How much memory you want the job to have
    - How many separate **tasks** you want ==> This is important.

**options for your shell script**

```sh
#!/bin/bash
#$ -V (set enviroment variables to those when job is submitted)
#$ -cwd (run the job from current working directory)
#$ -q tiny.q (This is the queue you want your job to go on)
#$ -N name (sets name of job) 
#$ -M email@address (set email address for job notifaction)
#$ -m options (when to send email notification)
   b (begining of job)
   e (end of job)
   a (abortion or rescheduling of job)
   n (never email)
   s (suspention of job)
   example -m ase 
#$ -t start-end:step Array job  (i.e. 1-5), :step is optional and is the step increment (1-6:2 would be 1 2 4 6). Environment variable $SGE_TASK_ID hold current position.
#$ -q queue_name 
#$ -l mem_free=1G,h_vmem=1.2G  (request node with 1G free memory and terminate if memory exceeds 1.2G. Adjust to requirements)
```
**Below is how to run the blast script once, across 50 nodes (using only the core options above)**

```sh
#!/bin/bash
#$ -cwd -V
#$ -q short.q
#$ -M arminder.deol@lshtm.ac.uk
#$ -N runtest_blast50n
#$ -l mem_free=2G,h_vmem=2G
#$ -t 1-50

module load R/4.0.3
Rscript run-batch-all.R -e SGE_TASK_ID -a 2000 -b parameters-and-targets -u output -t RC_IND_targets_RBv6.csv  -p RB_IND_parameters_v4.csv -x TBVxRC-3-RB-3.xml -r runRB-3.xml -s 777 -d . 
```
Copy and paste this into a text editor (it should recognise it as a .sh or .bat file) and save into the same folder where your R code, .sh or .bat other files are in the mounted drive. 

The lines starting with `#$` are those which specify parameters for the cluster job.

The line beginning `Rscript` points to the R script to run.

To submit the job, we use qsub

```sh
$ qsub nameofshellscript.sh
```
To check whats happening, type qstat and press enter - the 'state' column will show qw (queued) or r (running).

You should start seeing the output files (runtest.XXX = the console outputs from the R run where the 'e' in runtest.eXXX = errors and 'o' in runtest.oXXX = output). The logfiles should be in the output folder. To view any of these files (make sure you cd to wherever these files are):

```sh
$ less filename
```


**Where do output files go?** 
In general, output files go into a folder in your home space on the headnode (i.e. a subfolder of `/home/yourusername/`), which you should specify in _your R script_.

# Extra bits #

## Logging

- If you are running very long running jobs, you may want to know the progress of the job during runtime.
- There are two ways to do this I can think of:

1. Simple way: look at the R _console output_. By default, the console output for _each task_ is written to it's own output file, as specified in the shell script. In the example above:

`co/"${SGE_TASK_ID}"_co_traj.out` 

is that output file. Here, `$SGE_TASK_ID` (Sun Grid Engine Task ID) means the _index_ number of that task (so if you have 1000 tasks, each one has an index 1-1000). So task 1 will write out its console output to `co/1_co_traj.out`, task 2 to `2_co_traj.out` etc.

You can look at the individual `.out` files to keep an eye on what each R process is doing.

2. Alternatively, you can use a logging package, like `logging` in R, to specifically define log messages at different times, events and points in your R script and log that output to a specified file(s). This is more complex and difficult to summarise here, but code available if you want.

## Setting up a workflow for your R jobs

- It is a good idea to set up some kind of workflow for your cluster jobs.
- For example, when you submit a job, called, e.g. `india_vx_1`, what you want is for the output from that job to go into a folder specifically for that job, to prevent confusion with output from other jobs etc.
- There are many ways you can approach this problem:
  1. You can make your output folders ahead of time. Then you specify in your R script to dump all output into that location. Disadvantage: you need to keep manually making folders to store output for each job and keep updating the R script to reflect the destination.
  2. You use R itself to make the output _folder_ using some predefined process. For example, you can make R use the timestamp of the shell script file, the name of your job, or some combination thereof, to generate a unique output folder name. Then put output in that destination.
- Similarly, you should have a process for moving files _off_ the cluster ASAP. I suggest that you compress the folder containing your output files, on the cluster, then move that compressed archive to your computer (moving a single large file is often faster than moving thousands of small files).

### Useful R commands for manipulating files and the filesystem

If you prefer to work purely within R, you can tasks like zipping, moving, renaming files and making folders from within R itself. The advantage of this is that your process can be self contained within R (and thus portable), rather than writing shell scripts for the cluster, or your own computer etc. The disadvantage is that these types of operations are typically slower in R.

- `dir('foldername')` - list files in foldername
- `dir.exists('foldername')` - does foldername exist
- `dir.create('foldername')` - create foldername
- `file.exists('filename')` - does filename exist

Compressing files: install the `zip` R package, use the `zip()` command.

### Getting cluster job information from _inside a runnning R script_ - (**LSHTM**)

Suppose you want to simulate your model with 1,000 parameter sets (already extracted and in a CSV file). You set up a cluster job with 1,000 tasks. Each task is a separate R process, which you want to run a single parameter set. How do you get each R process to run a different parameter set?

The way I do this is by using the `SGE_TASK_ID` environment variable. As noted above, each task is allocated a task-id (index) number. You can get this number from within R using:

`GTI <- as.numeric(Sys.getenv("SGE_TASK_ID"))`

I then use `GTI` as the row number in the master parameter set datafile.

Additionally, you can also use `GTI` to tag your outputfiles, so that you can identify which task gave rise to which file.



