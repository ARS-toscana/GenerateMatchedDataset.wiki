## Contents

* [Context](#context)
* [Purpose](#purpose)
* [Structure of input data](#structure-of-input-data)
* [Structure of output data](#structure-of-output-data)
* [Arguments of the function](#arguments-of-the-function)
* [Subfunctions](#subfunctions)
* [Flow of the function](#flow-of-the-function)
* [How to install and use the package](#how-to-install-and-use-the-package)
* [Examples](#examples)

## Context

Matching is a common methodology to generate datasets where two groups of study units are balanced with respect to a set of characteristics. It is a crucial step in many observational study designs, as it provides a form of exchangeability, therefore supporting causality assessment.

While many functions are available in R to support matching, including [this](https://bookdown.org/paul/applied-causal-analysis/packages-functions.html) and [this](https://kosukeimai.github.io/MatchIt/), that provide rich sets of functionalities such as effect estimation, GenerateMatchedDataset has a focus on the generation of the matched dataset itself, including the case when time-dependent variables are used to match, and is agnostic with respect to how this dataset will be used.

Bootstrapping is in essence a sequence of steps of matching. This is computationally very intensive.

## Purpose

GenerateMatchedDataset takes as input at least two datasets, <i>exposed</i> and <i>candidate_matches</i>. The former lists units of observations just once, while the latter may observe units of observations across time. GenerateMatchedDataset generates pairwise combinations of the units of observations, matched on a number of criteria, which may or may not involve time. The complete set of pairs may be generated, or, a sampling and/or bootstrapping strategy may be specified.

This function supports two types of matching, of increasing complexity
   * <b>on variables</b> This is a type of matching where time is not involved: units of observations in the <i>exposed</i> dataset are matched to those in <i>candidate_matches</i> simply based on the values of a list of variables
   * <b>on variables and date</b> this is a type of matching where time is involved. The dataset os exposed is meant to be observed on aspecific date, stored in a variable often referred to as 't0'. In the dataset of candidate matches, each record is only valid during a time interval, whose extremes are stored in two variables. This is a particular case of a dataset of time-dependent records, see [Dataset of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables) for an explanation of what these datasets are. Units of observations in the <i>exposed</i> dataset are matched to those in <i>candidate_matches</i> based on a date, and units in <i>candidate_matches</i> may also be included in <i>exposed</i>, just on a different time span.
   
Additionally, within each of the previous types of matching, the matching with a variable (irrespective of whether it is TI or TD) may fall into one of two types
   * <b>exact</b>: this applies to all variable types and requests that the value of the variable in the unit in <i>exposed</i> is equal to the value in the unit in <i>candidate_matches</i>
   * <b>within a range</b>: this only applies to numeric or date types and requests that the value of the variable in the unit in <i>exposed</i> falls within a range (-infalue,supvalue) centered in the value in the unit in <i>candidate_matches</i> 

Matching can be executet naively, or, in case the datasets are large or there are memory limitations, in an iterative manner, using a threshold. The use of the threshold is described with an example [here](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Use-of-the-threshold).

Finally, as an option, the function executes bootstrapping. Two strategies for bootstrapping are implemented and are described [in this page](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Strategies-for-bootstrapping). 

## Structure of input data

The input datasets are the following
   * exposed dataset depends on how complex the match will be and is described in the subsection Data model of the main_input dataset
   * candidate_matches (mandatory): this is a dataset where each of the units of observations that are candidate matches for the units of main_input are listed, with one record per unit; the data model of this input dataset depends on how complex the match will be and is described in the subsection Data model of the candidate_matches dataset; this may be itself a time-dependent dataset (the concept of TD variables is described in the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables)

### Data model of the exposed dataset

The data model of the <i>exposed</i> dataset is specified via

* <i>unit_of_observation</i> (mandatory): this is the name of a variable that may be string or integer, and must have the same name and type across all input datasets
* <i>date</i> (non mandatory): this is the name of a date variable, it may be specified if the matching is based on a date
* <i>

### Data model of the candidate_matches dataset

...


[Back to the Wiki Contents](#contents)

## Notes

...

[Back to the Wiki Contents](#contents)

## Arguments of the function


```
output <- GenerateMatchedDataset(exposed = ...,
                                candidate_matches = ...,
                                unit_of_observation = ...,
                                type of matching = ['on variables', 'on variables and date'],  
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
                                methodology_for_bootstrapping = ["No bootstrapping", ...]                                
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

Name of a data.table. The exposed data table is the dataset where exposed are stored. The requirements on its data model are described in [this section](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#data-model-of-the-exposed-dataset). 

<i>candidate_matches</i>

Name of a data.table. The candidate_matches data table is the dataset where candidate matches are stored The requirements on its data model are described in [this section](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#data-model-of-the-candidate_matches-dataset).

<i>unit_of_observation</i>
                                
Character. It's the name of the variable included both in exposed and in candidate_matches where the value of the unit of observation is stored.

Example: unit_of_observation = "person_id",

<b> Arguments describing the matching </b>

<i>type_of_matching</i> 

'on variables', 'on variables and date' 

...

   - <i> currently implemented: no and set to 'on variables and date' </i>


<i>time_variable_in_exposed</i>

Specifies the name of the variable in the exposed dataset where the value of t0 is stored. Only specified if type_of_matching is 'on variables and date'.

<i>time_variables_in_candidate_matches</i>

Specifies the pair of variables in the candidate_matches dataset that identify the interval of validity of the record. The first variable of the pair is the start of the interval, and the second the end, therefore the first must always be before or equal to the second. Moreover, two observations with the same value of UoO must have non-overlapping intervals.

Only specified if type_of_matching is 'on variables and date'.

   - <i> In the current implementation this is not available, instead a specification must be added in range_of_variables_with_range_matching  </i>

<i>variables_with_exact_matching</i>

Vector of characters. This is the list of variables included both in exposed and in candidate_matches where the matching is requested to be exact. They can be of any type.

<i>variables_with_range_matching</i>

Vector of characters. This is the list of variables included both in exposed and in candidate_matches where the matching is requested to be with a range. The range is futher specified in range_of_variables_with_range_matching, which cannot be missing is this argument is specified. They must be numeric or dates.

<i>range_of_variables_with_range_matching</i>

List of pairs of numbers, as many as the elements of the vector variables_with_range_matching. If variables_with_range_matching is specified, then range_of_variables_with_range_matching must be specified as well: the first element of the pair specifies the lower extreme of the range to be subtracted from the coresponding element in variables_with_range_matching, and the second identifies the upper extreme, to be added to the corresponding element in variables_with_range_matching.

Example: range_of_variables_with_range_matching = list(c(1,1),c(4,5.5))

<i>rule_for_matching_on_dates</i>

Character. The options are the following:
   - 'exact': the value of time_variable_in_exposed must be included between the extremes of the interval identified by time_variables_in_candidate_matches
   - 'with range': the value of time_variable_in_exposed with a range, specified ...,  must overlap the interval identified by time_variables_in_candidate_matches 
   - 'historical': the value of time_variable_in_exposed minus a time, specified ..., must be included between the extremes of the interval identified by time_variables_in_candidate_matches 
   - 'historical with range': the value of time_variable_in_exposed with a range, specified ..., minus a time, , specified ...,  must overlap the interval identified by time_variables_in_candidate_matches 

 - <i> In the current implementation only 'exact' matching of dates is available   </i>

<i>exclude_sameUoO</i>

Boolean, default 'TRUE'. If this is TRUE, and exposed cannot be matched to a candidate match with the same value of the variable unit_of_observation.

<i>algorithm_for_matching</i>

String. It represents the mechanism to produce tha matching and/or each step of the bootstrapping. The possible values are
  - 'naive': it means that matching is attempted directly
  - 'with threshold': it means that matching is done in batches, attempting to avoid that datasets with number of rows larger than a specified threshold are ever created. If this si specified, <i>threshold</i> needs to be specified as well.

<i>threshold</i>

Integer. Available if <i>algorithm_for_matching</i> is set to 'with theshold'. This represents the maximum number of records that will be produced during a step of the matching/bootstrapping. This maximum will be estimated and the procedure will be split in batches in such a way that this threshold is not attained. The procedure is explained with an example [here](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Use-of-the-threshold). If this is not specified, the procedure will not be split in batches.

Example: threshold = 10000000,

<i>seeds_for_sampling</i> 

This is a vector of numbers that will be used in the random steps of the procedure. The vector must be ... long.

<i>technical_details_of_matching</i>

...

<i>output_matching</i>

...

<b> Arguments describing the sampling </b>

<i>sample_size_per_exposed</i>

If all matched records are to be saved: this must be set to N
If sampling of matched records is requested: this is an integer, storing the number of matches that must be sampled for each exposed. 

<i>type_of_sampling</i>

'with replacement', 'without replacement', ...

<b> Arguments describing the bootstrapping </b>

<i>methodology_for_bootstrapping</i>

The default for this argument is "No bootstrapping". Other options are "Sample exposed" and "Sample units of observations", and are decsribed [here](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Strategies-for-bootstrapping).

 - <i> In the current implementation only 'Sample units of observations' is available, and is default if number_of_bootstrapping_samples is specified  </i>


<i>number_of_bootstrapping_samples</i>

This argument is only allowed if <i>methodology_for_bootstrapping</i> is different from "No bootstrapping"

<b> Auxiliary arguments</b>

<i>temporary_folder</i>

Name of the folder where temporary files are stored.

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Subfunctions

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Flow of the function

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## How to install and use the package

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)


## Examples

### Example 1

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

### Example 2

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

### Example 3

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

### Example 4

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

### Example 5

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)
