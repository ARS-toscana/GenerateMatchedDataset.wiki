Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value change across time. An example may be the address, or the history of covid infections, or ageband. This is different from variables indicating a time-independent state, such as birth date. TD variables are also different from date variables that record the date when an event occur, because they store a state that has a start and an end.

# Codebook and data model of a TD-variable dataset

TD-variable datasets should be specified in a codebook with
  * the complete span of time across which they are observed for each unit of observation;
  * the type;
  * the admissible values, including missing if admissible;
  * the default value, if any;

The TD-variable dataset should contain the following variables
  * the unit of observation
  * the start and end date of each record: such time spans cannot overlap across multiple records of the same unit of observation
  * the value that the variable has between start and end date of the record

# Creating a TD-single-variable dataset with simple algorithms

...

# Creating a TD-multi-variable dataset based on TD-single-variable datasets

The function [MergeTimeDependentVariables](https://github.com/ARS-toscana/MergeTimeDependentVariables/wiki) creates TD-multi-variable dataset based on TD-single-variable datasets.

[Back to the GenerateMatchedDataset Wiki](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)