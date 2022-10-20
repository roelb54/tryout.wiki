### Age 

The number of age classes is usually  82: one for every year from 0 to 79, one for people aged 80-89 and one for people aged 90-99.

### Births and aging

Birthrate is determined from the country specific UNPOP data files: population interpolated by single age and single year from 1950-2100 ([https://population.un.org/wpp/Download/Standard/CSV/](https://population.un.org/wpp/Download/Standard/CSV/)).

Newborns are added once per year after aging is applied i.e. shifting each one year age group to the next higher age group (ref Schenzle).

### Adjusting the population composition

Population composition is continuously adjusted to fit UNPOP data:
* from UNPOP data, for each single year age group, the rate **_a_** to adjust the size of that age group is derived 
* the actual death rate due to HIV and TB is subtracted from **_a_**
* **_a_** is applied to adjust population size (in fact **_a_** is added to other sources of derivatives of the matrix of state variables)




