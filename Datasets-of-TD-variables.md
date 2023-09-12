Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value change across time. An example may be the address, or the history of covid infections, or ageband. This is different from variables indicating a time-independent state, such as birth date. TD variables are also different from date variables that record the date when an event occur, because they store a state that has a start and an end.

TD-variables should be specified in a codebook with
  * the complete span of time across which they are observed for each unit of observation;
  * the type;
  * the admissible values, including missing if admissible;
  * the default value, if any;

The dataset storing a TD variable should contain the following variables
  * the unit of observation
  * the start and end date of each record: such time spans cannot overlap across multiple records of the same unit of observation
  * the value that the variable has between start and end date of the record

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)