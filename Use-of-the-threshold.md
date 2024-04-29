

To explain how the threshold is used, we will use a dummy example.

Consider the following dataset of exposed, where person_id is the unit of observation:

| person_id | t0  | age | SES | REGION |
|-----------|-----|-----|-----|--------|
| 1         | 340 | 45  | 2   | 1      |
| 2         | 470 | 30  | 2   | 5      |
| 3         | 299 | 45  | 2   | 1      |
| 4         | 341 | 26  | 1   | 5      |
| 5         | 356 | 36  | 2   | 5      |
| 6         | 439 | 21  | 1   | 9      |

This must be matched with the following dataset of candidate matches, based on exact match of SES and REGION, and +/- 1 range match on age

| person_id | start | end | age | SES | REGION |
|-----------|-------|-----|-----|-----|--------|
| 1         | 1     | 339 | 45  | 2   | 1      |
| 7        | 1     | 449 | 35  | 2   | 5      |
| 7        | 450   | 621 | 35  | 3   | 5      |
| 8       | 1     | 409 | 45  | 2   | 1      |
| 8       | 410   | 601 | 45  | 3   | 1      |
| 9       | 1     | 357 | 26  | 1   | 5      |
| 10       | 1     | 324 | 31  | 2   | 8      |
| 11       | 1     | 375 | 35  | 2   | 5      |
| 12      | 1     | 720 | 21  | 1   | 9      |
| 13      | 1     | 720 | 21  | 1   | 9      |
| 14      | 1     | 720 | 21  | 1   | 9      |
| 15      | 98    | 720 | 22  | 1   | 9      |
| 16      | 1     | 450 | 22  | 1   | 9      |
| 16      | 451   | 720 | 22  | 1   | 10     |

Note that each unit of observation is only repeated once in the exposed dataset, but in the candidate matches several units are repeated more than once because their values change across time. Also, the unit with person_id = 1 is included both as exposed and as candidate match, but t0 is outside the span of start and end.

Now, let's first count all the combinations of values of the matching variables in the exposed


<i>unique_combinations_exposed</i>

| SES | REGION | age | frequency_exposed|
|-----|--------|-----|------------------|
| 2   | 1      | 45  | 2                |
| 2   | 5      | 30  | 1                |
| 1   | 5      | 26  | 1                |
| 2   | 5      | 36  | 1                |
| 1   | 9      | 21  | 1                |


and in the candidate matches

<i>unique_combinations_cm</i>

| SES | REGION | age | frequency_cm |
|-----|--------|-----|--------------|
| 2   | 1      | 45  | 2            |
| 2   | 5      | 35  | 2            |
| 3   | 5      | 35  | 1            |
| 3   | 1      | 45  | 1            |
| 1   | 5      | 26  | 1            |
| 2   | 8      | 31  | 1            |
| 1   | 9      | 21  | 3            |
| 1   | 9      | 22  | 2            |
| 1   | 10     | 22  | 1            |

We can then merge the two aggregated datasets unique_combinations_exposed and unique_combinations_cm using the matching rule, and obtain the following datset

<i>matched_combinations</i>

| SES | REGION | age | i.age | frequency_exposed | frequency_cm | frequency_record |
|-----|--------|-----|-------|-------------------|--------------|------------------|
| 2   | 1      | 45  | 45    | 2                 | 2            | 4                |
| 2   | 5      | 36  | 35    | 1                 | 2            | 2                |
| 1   | 5      | 26  | 26    | 1                 | 1            | 1                |
| 1   | 9      | 21  | 21    | 1                 | 3            | 3                |
| 1   | 9      | 21  | 22    | 1                 | 2            | 2                |

where the last column is calculated as follows 

```
frequency_record = frequency_exposed x frequency_cm. 
```

This is the maximum frequency with which the corresponding combination of values of the matching variables in the exposed and candidate matches may appear in the matched dataset. <b> Notably, this dataset already displays that some exposed will not be matched with any candidate match, because their combination of values is not included in this dataset (example: person_id = 2)</b>

For our purposes, we want to obtain the maximum frequency of the occurrence of a combination in the <i>exposed</i>. Since the matching is with range, a same combination in the exposed may appear in multiple rows. In this example, the last two rows have the same combination of values in the exposed. Therefore, we  we need to add the frequency of the records with same values in the exposed. In the example, the result is the following.

<i>max_freq_of_combinations_of_values_in_exposed</i> 

| SES | REGION | age | frequency_combination |
|-----|--------|-----|-----------------------|
| 2   | 1      | 45  | 4                     |
| 2   | 5      | 36  | 2                     |
| 1   | 5      | 26  | 1                     |
| 1   | 9      | 21  | 5                     |

The rows of this dataset must be grouped in groups in an optimal manner, in such a way that the sum of the frequency of each group is below the threshold, the number of groups is minimal, and the distribution of variables within group is as homogeneous as possible.

If we set the threshold to 5, we can set 3 groups, as follows

| SES | REGION | age | frequency_combination | batch_number |
|-----|--------|-----|-----------------------|--------------|
| 2   | 1      | 45  | 4                     | 2            |
| 2   | 5      | 36  | 2                     | 3            |
| 1   | 5      | 26  | 1                     | 2            |
| 1   | 9      | 21  | 5                     | 1            |

The first group contains the last row only, because it already fits the threshold. Then the second group contains the first and third combination, which total exactly the threshold. The remaining row is in the third batch.

The code generating this example is stored [here](https://github.com/ARS-toscana/GenerateMatchedDataset/blob/development/Example%200/use_of_threshold.R).
