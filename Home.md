## Contents

* [Context](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#context)
* [Purpose](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#arguments-of-the-function)
* [Subfunctions](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#subfunctions)
* [Flow of the function](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#flow-of-the-function)
* [Examples](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#examples)

## Context

Matching is a common methodology to generate datasets where two groups of study units are balanced with respect of a set of characteristics. It is a crucial step in many observational study designs, as it provides a form of exchangeability, therefore supporting causality assessment.

While many functions are available in R to support matching, including [this](https://bookdown.org/paul/applied-causal-analysis/packages-functions.html) and [this](https://kosukeimai.github.io/MatchIt/), that provide rich sets of functionalities such as effect estimation, GenerateMatchedDataset has a focus on the generation of the matched dataset itself, including the case when time-dependent variables are used to match, and is agnostic with respect to how this dataset will be used.

## Purpose

GenerateMatchedDataset takes as input at least two datasets, <i>exposed</i> and <i>candidate_matches</i>. The former lists units of observations just once, the latter may observe units of observations across time. GenerateMatchedDataset generates pairwise combinations of the units of observations, matched on a number of criteria, which may or may not involve time. The complete set of pairs may be generated, or, a sampling and/or bootstrapping strategy may be specified.

This function supports three types of matching, of increasing complexity
   * <b>on variables</b> this is a type of matching where time is not involved: units of observations in the <i>main_input</i> dataset are matched to those in <i>candidate_matches</i> simply based on the values of a list of variables
   * <b>on variables, date, and TI variables</b> this is a type of matching where time is involved, in a relatively simple manner: units of observations in the <i>main_input</i> dataset are matched to those in <i>candidate_matches</i> based on a date, and units in <i>candidate_matches</i> may also be included in <i>main_input</i>, just on a different time span; however, matching is still simply based on the values of a list of variables that never change across time, that is, are time-indipendent variables (TI variables)
   * <b>on variables, date, TI variables and TD variables</b> as in the previous case, matching is occurring on specified dates; in addition, matching variables may also include some time-dependent variables (TD variables). See the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables) for an explanation of what these variables are and how they are stored.

Additionally, within each of the previous types of matching, the matching with a variable (irrespective of whether it is TI or TD) may fall in one of two types
   * <b>exact</b>: this applies to all variable types, and requests that the value of the variable in the unit in <i>main_input</i> is equal to the value in the unit in <i>candidate_matches</i>
   * <b>within a range</b>: this only applies to numeric or date types, and requests that the value of the variable in the unit in <i>main_input</i> falls within a range (-infalue,supvalue) centered in the value in the unit in <i>candidate_matches</i> 

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Structure of input data

The input datasets are the following
   * exxposedataset depends on how complex the match will be and is described in the subsection Data model of the main_input dataset
   * candidate_matches (mandatory): this is a dataset where each of the units of observations that are candidate matches for the units of main_input are listed, with one record per unit; the data model of this input dataset depends on how complex the match will be and is described in the subsection Data model of the candidate_matches dataset; this may be itself a time-dependent dataset (the concept of TD variables is described in the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables)
   * TD_variables_datasets (non mandatory): this is a list of datasets, each including one or more TD variables observed on the unit of observations of candidate_matches; the concept of TD variables is described in the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables), and the specific data model of this input dataset is described in the subsection Data model of the TD_variables_datasets dataset(s)

### Data model of the exposed dataset

The data model of the <i>exposedt</i> dataset is specified via

* <i>unit_of_observation</i> (mandatory): this is the name of a variable that may be string or integer, and must have the same name and type across all input datasets
* <i>date</i> (non mandatory): this is the name of a date variable, it may be specified if the matching is based on a date
* <i>

### Data model of the candidate_matches dataset

...

### Data model of the TD_variables_datasets dataset(s)

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Notes

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Arguments of the function


```
output <- GenerateMatchedDataset(exposed = ...,
                                candidate_matches = ...,
                                unit_of_observation = ...,
                                type of matching = ['on variables', 'on variables, date, and TI variables', 'on variables, date, TI variables and TD variables'],  
				[
                                time_variable_in_exposed = ...,
                                time_variables_in_candidate _matches = ...,
                                variables_with_exact_matching = ...,
                                variables_with_range_matching = ...,
                                range_of_variables_with_range_matching = ..., 
                                additional_matching_rules = ...,                              
                                rule_for_matching_on_dates = ...,                              
                                output_matching = ...,    
                                seeds_for_sampling = ...,                            
                                sample_size_per_exposed = 1,
                                methodology_for_bootstrapping = "No bootstrapping",                                
                                number_of_bootstrapping_samples = ...,                                
                                type_of_sampling = ...,
                                exclude_sameUoO = TRUE,
                                algorithm_for_matching = ...,
                                threshold = ...,
                                technical_details_of_matching = ...
                                ]
                    ) 
```
[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

<b> Arguments describing the input datasets </b>

<i>exposed</i>

The exposed data table ...

...

<i>candidate_matches</i>

The candidate_matches data table ...
...

<i>unit_of_observation</i>
                                
...

<b> Arguments describing the matching </b>

<i>type of matching</i> 

'on variables', 'on variables, date, and TI variables', 'on variables, date, TI variables and TD variables'],  

...

<i>time_variable_in_exposed</i>

...

<i>time_variables_in_candidate _matches</i>

...

<i>variables_with_exact_matching</i>

...

<i>variables_with_range_matching</i>

...

<i>range_of_variables_with_range_matching</i>

...

<i>rule_for_matching_on_dates</i>

...

<i>exclude_sameUoO</i>

...

<i>algorithm_for_matching</i>

...

<i>threshold</i>

...

<i>technical_details_of_matching</i>

...

<i>output_matching</i>

...

<b> Arguments describing the sampling </b>
<i>seeds_for_sampling</i> 

...


<i>sample_size_per_exposed</i>

...

<i>type_of_sampling</i>

...

<b> Arguments describing the bootstrapping </b>

<i>methodology_for_bootstrapping</i>

The default for this argument is "No bootstrapping". Other options are "Sample exposed" and "Sample units of observations".

<i>number_of_bootstrapping_samples</i>

This argument is only allowed if <i>methodology_for_bootstrapping</i> is different from "No bootstrapping"

...




[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Subfunctions

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Flow of the function

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Examples

### Example 1

...

