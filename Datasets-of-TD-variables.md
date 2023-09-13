Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value change across time. An example may be the address, or the history of covid infections, or ageband. This is different from variables indicating a time-independent state, such as birth date. TD variables are also different from date variables that record the date when an event occur, because TD variables store a state that has a start and an end.

A TD-variable dataset is <b>TD-single-variable dataset</b> if it bears the values of a single variable, as follows

|person_id|start_date|end_date|valuevar|
|----------|----------|----------|----------|
|P01|1|27|A |
|P01|28|760|B|
|P02|1|356|B|
|P02|357|562|C|

and is a <b>TD-multi-variable dataset</b> if it bears the values of multiple variables, as follows

|person_id|start_date|end_date|valuevar1|valuevar2|valuevar3|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|A|15Jan2012|4|
|P01|16|27|A|23Oct2022|4|
|P01|28|720|B|23Oct2022|4|
|P01|721|760|B|23Oct2022|5|

# Codebook and data model of a TD-variable dataset

TD-variable datasets should be specified in a codebook with
  * the complete span of time across which the TD variable(s) are observed for each unit of observation;
  * for each variable
      * the description;
      * the type;
      * the admissible values, including missing if admissible;
      * the default value, if any.

An example of codebook of a TD-single-variable dataset is [here](https://vac4eu.github.io/CVM/step_4/d3-td-condi/).

The TD-variable dataset should contain the following variables
  * the unit of observation
  * the start and end date of each record: such time spans cannot overlap across multiple records of the same unit of observation; if no end date is available, is is assumed that it is the day before the start of the next record of the same unit of observation, or the end of the study period
  * the value that the variable(s) has/have between start and end date of the record

# Creating a TD-single-variable dataset with simple algorithms

...

# Creating a TD-multi-variable dataset based on TD-single-variable datasets

The function [MergeTimeDependentVariables](https://github.com/ARS-toscana/MergeTimeDependentVariables/wiki) creates TD-multi-variable dataset based on TD-single-variable datasets.

[Back to the GenerateMatchedDataset Wiki](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)