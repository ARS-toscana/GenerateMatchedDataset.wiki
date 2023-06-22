## Contents

* [Context](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#context)
* [Purpose](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#examples)

## Context

Matching is a common methodology to generate datasets wehere two groups of study units are balanced with respect of a set of characteristics. It is a crucial step in many observational study designs, as it provides a form of exchangeability, therefore supporting causality assessment.

While [many functions are available in R](https://bookdown.org/paul/applied-causal-analysis/packages-functions.html) to support matching, that provide rich sets of functionalities such as balance verification and effect estimation, this function has a focus on the generation of the matched dataset itself and is agnostic with respect to its next use.

## Purpose

GenerateMatchedDataset takes as input at least two datasets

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
output <- GenerateMatchedDataset(input_cases = ...,
                                 input_controls = ...,  
				[
                                ... = ...,
                                ... = ...,
                                ]
                    ) 
```
<i>input_cases</i>

The input data table ...

<i>input_controls</i>


...


[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki#contents)

## Examples

### Example 1

...

