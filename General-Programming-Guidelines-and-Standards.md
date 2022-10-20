This is an attempt to standardise the libraries, programming conventions and practices we will use in the **tbvax** model and associated processing scripts.

> **Remember that code will be _read_ far more times than it will be _written_**.

> **Don't try to be clever with the code. Write the simplest code to get the job done. Your future self will thank you.**

> Code must be **correct**, **simple**, and **fast**, _in that order_.


## Packages

- In general, we will try to reduce the number of packages used across the project and try to stick to the base R paradigm.
- For now, we will try to avoid the **tidyverse** paradigm.

Proposed minimum list of packages (_other than core model_):

1. `here` - still the best option for anchoring projects, auto-detecting project roots, etc.
2. `data.table` - best in class CSV handling, good data structure
3. `renv` - to ensure everyone is using a consistent set of packages, of the same version, etc.
4. `digest` - hashing package
5. `log4r` - logging
6. `fst` - binary data storage format.
7. `viridis` - colorblind accessible colour palettes for plotting.

## Practices

- Make tasks that you do repeatedly and consistently into functions. These are consistent, repeatable and easy to change throughout the code if necessary.
- **Don't** re-implement functions that already exist in packages, or base R.
- Reuse code - particularly functions - where you can.
- To facilitate reuse, **please** separate the _definition_ of a function from its _use_. Function definitions should live in separate R files, which are sourced when the functions are needed.
- Always try to make code portable: use relative file paths.
- **DO NOT USE uninformative variable names**: no "table_1", "plot_abc1", "a1" or other generic names / symbols. Please use variable names which are _meaningful_. This makes code easier to read.
- USE A LINTER / STYLER. This makes code easier to read.
- Be very generous when writing comments and explanatory text.

### Data Formats

- Use either `csv` or `fst` for storing data. `fst` is preferred for _huge_ files.
    - **Enable compression when writing out fst files** - use: `write_fst(dataframe, filepath, compress=100)`
- Try and store data in the "long" format - this makes merging tables easier and is more useful for plotting.
- Always tag your data with its associated parameter set ID.

### Specific recommendations

#### Data Handling

1. Use `data.tables` rather than `data.frames`.
2. Use `fread` instead of `read.csv`.

## Git

> Use git to its fullest potential.

- The whole point of git is _version control_. That is, a file can be reverted to a previous state following a change.
- Therefore, if you have a file named _important_file.csv_, which is **committed** in git history, and you replace it, you _do not need to rename the original file_ as _important_file_orig.csv_ and save a copy. You can just replace it. If you need to recover the previous version, use git.
- Do not store _data_ in git.

## Code Styling and Linting

- Using a code styler / linter isn't just about aesthetics. There are three good reasons to do so
  1. It enforces a consistent style of code formatting when working in a team. It makes code more readable
  2. The stylers catch errors, sometimes.
  3. When looking at diffs, e.g. using Windiff, it removes arbitrary whitespace and conventions used by different programmers.

So please: use a styler.

Specifically:

https://styler.r-lib.org/

## Plotting

To ensure accessibility, please use install the `viridis` package. This will install a number of colour palettes which are tuned to maximise readability for common forms of colorblindness.

**Please use option "C" - "plasma"** as the default colour palette in all plots.