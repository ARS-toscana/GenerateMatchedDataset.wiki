## Contents

* [Definitions](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#definitions)
* [Codebook and data model of a TD-variable dataset](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#codebook-and-data-model-of-a-td-variable-dataset)
* [Creating a TD-single-variable dataset from longitudinal data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#creating-a-td-single-variable-dataset-from-longitudinal-data)
* [Creating a TD-multi-variable dataset based on TD-single-variable datasets](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#creating-a-td-multi-variable-dataset-based-on-td-single-variable-datasets)

## Definitions 

Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value may change across time. An example may be the address, or the history of covid infections, or ageband. 

A TD-variable dataset is a <b>TD-single-variable dataset</b> if it bears the values of a single variable, as follows

|person_id|start_date|end_date|value_of_address|
|----------|----------|----------|----------|
|P01|1|27|Berlin |
|P01|28|760|Rome|
|P02|1|356|Rome|
|P02|357|562|Paris|

and is a <b>TD-multi-variable dataset</b> if it bears the values of multiple variables, as follows

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|
|P01|16|27|Berlin|23Oct2022|4|
|P01|28|720|Rome|23Oct2022|4|
|P01|721|760|Rome|23Oct2022|5|

TD variables are different from variables indicating a time-independent state, such as birth date. 

## Codebook and data model of a TD-variable dataset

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

## Creating a TD-single-variable dataset from longitudinal data

### At least one record, ever

This is a variable that turns to 1 the first time when a person is recorded with a family of records, and never turns 0 again. Before that moment, the value of the variable is 0, starting with the moment when the person enters the study)

1) we first create the TD-variable dataset where the presence in the study is stored as a TD-variable, for example we have a population of 3 subjects as follows

|person_id|start_date|end_date|value_of_in_study_period|
|----------|----------|----------|----------|
|P01|1|675|1 |
|P02|100|760|1|
|P03|1|675|1 |

2) we create the dataset D_EVENT where the first record of interest is stored. Assume that P01 never has a record of interest, P02 has it before the study starts, and P03 has it during the study, as follows

|person_id|date_of_event|
|----------|----------|
|P02|50|
|P03|75|

3) we merge the previous two datasets to retrieve the end of study period for each subject in D_EVENT, and set value_of_variable as 1 in such periods

|person_id|date_of_event|end_of_study_period|value_of_variable|
|----------|----------|----------|----------|
|P02|50|760|1|
|P03|75|675|1|

4) We use the function [data.dable::Foverlaps](https://www.rdocumentation.org/packages/data.table/versions/1.14.8/topics/foverlaps) to merge the two datasets and obtain the requested TD-single-variable dataset

|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P01|1|675|0 |
|P02|100|760|1|
|P03|1|75|0 |
|P03|76|675|1 |

### At least one record in the past X days

...

### At least one record in the past X days OR at least one different record in the past Y days

...

### At least one record in the past X days AND at least one different record in the past Y days

...


## Creating a TD-multi-variable dataset based on TD-single-variable datasets

The function [MergeTimeDependentVariables](https://github.com/ARS-toscana/MergeTimeDependentVariables/wiki) can be used to create a TD-multi-variable dataset based on TD-single-variable datasets. Visit the [wiki of MergeTimeDependentVariables](https://github.com/ARS-toscana/MergeTimeDependentVariables/wiki) to learn how to use this function.

[Back to the GenerateMatchedDataset Wiki](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)