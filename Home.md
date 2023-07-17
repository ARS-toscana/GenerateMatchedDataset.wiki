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

GenerateMatchedDataset takes as input at least two datasets, <i>input</i> and <i>candidate_matches</i>.

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Structure of input data

The input datasets ...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Notes

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Arguments of the function


```
output <- GenerateMatchedDataset(input = ...,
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

