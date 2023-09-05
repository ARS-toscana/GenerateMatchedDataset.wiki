## Contents

* [Context](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#context)
* [Purpose](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#examples)

## Context

Matching is a common methodology to generate datasets where two groups of study units are balanced with respect of a set of characteristics. It is a crucial step in many observational study designs, as it provides a form of exchangeability, therefore supporting causality assessment.

While many functions are available in R to support matching, including [this](https://bookdown.org/paul/applied-causal-analysis/packages-functions.html) and [this](https://kosukeimai.github.io/MatchIt/), that provide rich sets of functionalities such as effect estimation, GenerateMatchedDataset has a focus on the generation of the matched dataset itself, including the case when time-dependent variables are used to match, and is agnostic with respect to how this dataset will be used.

## Purpose

GenerateMatchedDataset takes as input at least two datasets, <i>main_input</i> and <i>candidate_matches</i>, each listing units of observations just once. It generates pairwise combinations of the units of observations, matched on a number of criteria, which may or may not involve time. A limited number of pairs per each unit of observation of <i>main_input</i> may be specified, or the complete set of pairs may be generated, if requested and if memory allows.

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Structure of input data

The input datasets are the following
   * main_input (mandatory): this is a dataset where each of the units of observations to be matched are listed, with one record per unit; the data model of this input dataset depends on how complex the match will be and is described in the subsection Data model of the main_input dataset
   * candidate_matches (mandatory): this is a dataset where each of the units of observations that are candidate matches for the units of main_input are listed, with one record per unit; the data model of this input dataset depends on how complex the match will be and is described in the subsection Data model of the candidate_matches dataset
* time_dependent_variables_datasets (non mandatory): this is a list of datasets, each including one or more time-dependent variables observed on the unit of observations of candidate_matches; the concept of time-dependent variables is described in the page Datasets of time-dependent variables, and the specific data model of this input dataset is described in the subsection Data model of the time_dependent_variables_datasets dataset

### Data model of the candidate_matches dataset


[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Notes

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Arguments of the function


```
output <- GenerateMatchedDataset(main_input = ...,
                                 candidate_matches = ...,  
				[
                                ... = ...,
                                ... = ...,
                                ]
                    ) 
```
<i>input</i>

The input data table ...

<i>candidate_matches</i>


...


[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Examples

### Example 1

...

