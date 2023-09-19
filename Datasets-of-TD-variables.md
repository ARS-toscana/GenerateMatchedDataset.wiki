## Contents

* [Definitions](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#definitions)
* [Codebook and data model of a TD-variable dataset](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#codebook-and-data-model-of-a-td-variable-dataset)
* [Creating a TD-single-variable dataset from longitudinal data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#creating-a-td-single-variable-dataset-from-longitudinal-data)
* [Creating a TD-multi-variable dataset based on TD-single-variable datasets](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables#creating-a-td-multi-variable-dataset-based-on-td-single-variable-datasets)

## Definitions 

Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value may change across time. An example may be the address, or the history of covid infections, or ageband. 

A <b>TD-variable dataset</b> is a dataset carrying the values of one or more TD-variables on a group of units of observations.  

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

This is a variable that turns to 1 the first time when a person is recorded with a family of records and never turns 0 again. Before that moment, the value of the variable is 0, starting with the moment when the person enters the study

1) we first create the TD-variable dataset where the presence in the study is stored as a TD-variable, for example we have a population of 3 subjects as follows

|person_id|start_date|end_date|value_of_in_study_period|
|----------|----------|----------|----------|
|P01|1|675|1|
|P02|100|760|1|
|P03|1|300|1|
|P03|500|675|1|

2) we create the dataset D_EVENT where the first record of interest is stored. Assume that P01 never has a record of interest, P02 has it before the study starts, and P03 has it during the study, as follows

|person_id|date_of_event|
|----------|----------|
|P02|50|
|P03|75|

3) we merge TD-variable and D_EVENT with a left join. This will retain all TD-variable rows

|person_id|start_date|end_date|date_of_event|
|----------|----------|----------|----------|
|P01|1|675|NA|
|P02|100|760|50|
|P03|1|300|75|
|P03|500|675|75|

4) we split the merged dataset. df_between will contain only rows where date_of_event is between start_date and end_date (start_date EXCLUDED). df_trivial contains all the remaining rows

df_between: 
|person_id|start_date|end_date|date_of_event|
|----------|----------|----------|----------|
|P03|1|300|75|

df_trivial: 
|person_id|start_date|end_date|date_of_event|
|----------|----------|----------|----------|
|P01|1|675|NA|
|P02|100|760|50|
|P03|500|675|75|

5) we can set value_of_variable inside df_trivial as 1 if date_of_event is not missing and less or equal than the start_date. 0 otherwise

|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P01|1|675|0|
|P02|100|760|1|
|P03|500|675|1|

6) then we split df_between in two dataset.
The first one will censor the end_date at the moment before the date_of_event. value_of_variable will be set to 0
The second one will censor the start_date at the moment of the date_of_event. value_of_variable will be set to 1

df_between_before:
|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P03|1|74|0|

df_between_after:
|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P03|75|300|1|

7) finally we can merge df_trivial, df_between_before, df_between_after and then order it.

|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P01|1|675|0|
|P02|100|760|1|
|P03|1|74|0|
|P03|75|300|1|
|P03|500|675|1|

### At least one record in the past X days

This is a variable that turns to 1 the whenever a person is recorded with a family of records, and turns 0 after X = 90 days. Before the first such record moment, the value of the variable is 0, starting with the moment when the person enters the study

1) we first create the TD-variable dataset where the presence in the study is stored as a TD-variable, for example we have a population of 3 subjects as follows

|person_id|start_date|end_date|value_of_in_study_period|
|----------|----------|----------|----------|
|P01|1|675|1 |
|P02|100|760|1|
|P03|1|675|1 |

2) we create the dataset D_EVENT where all the record of interest are stored. Assume that P01 never has a record of interest, P02 has it before the study starts, and then another time after 200 days, and P03 has it during the study three times, once after 80 days, and the second time after 300 days, as follows

|person_id|date_of_event|
|----------|----------|
|P02|50|
|P02|250|
|P03|75|
|P03|155|
|P03|455|

3) we create the end of the period, by adding 90 to each date of event

|person_id|date_of_event|end_date|value_of_variable|
|----------|----------|----------|----------|
|P02|50|140|1|
|P02|250|340|1|
|P03|75|165|1|
|P03|155|245|1|
|P03|455|545|1|

4) we collapse all the records having the same value 1, using the CreateSpells function: the fist two periods of P03 collapse into one

|person_id|date_of_event|end_date|value_of_variable|
|----------|----------|----------|----------|
|P02|50|140|1|
|P02|250|340|1|
|P03|75|245|1|
|P03|455|545|1|

5) as in the previous example, we use the function [data.dable::foverlaps](https://www.rdocumentation.org/packages/data.table/versions/1.14.8/topics/foverlaps) to merge the two datasets and obtain the requested TD-single-variable dataset. Note that P0 is always 0, while P2 starts as 1 but then turns 0, then 1 again, then again 0, and P3 starts with 0, and also turns 1 twice before getting back to 0.

|person_id|start_date|end_date|value_of_variable|
|----------|----------|----------|----------|
|P01|1|675|0 |
|P02|100|140|1|
|P02|141|249|0|
|P02|250|340|1|
|P02|341|760|1|
|P03|1|74|0 |
|P03|75|245|1 |
|P03|246|454|0 |
|P03|455|545|1 |
|P03|546|675|0 |

### At least one record in the past X days OR at least one different record in the past Y days

...

### At least one record in the past X days AND at least one different record in the past Y days

...


## Creating a TD-multi-variable dataset based on TD-single-variable datasets

The function [data.dable::foverlaps](https://www.rdocumentation.org/packages/data.table/versions/1.14.8/topics/foverlaps) can be used to create a TD-multi-variable dataset based on TD-single-variable datasets. 



[Back to the GenerateMatchedDataset Wiki](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)