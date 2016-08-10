This algorithm can search for the group(s) with highest correlation coefficient under different combination of questions.

###Usage:
Import `correlation-maxGroupByQuestion.R`, then call

`generateCor(grouping, questions, resultLimit, minRecord, isPositive, isReadable)`

where

`grouping` is a vector of column names, where these columns are used to identify different groups of records

`questions` is a vector of column names, where these columns are questions that may be correlated

`resultLimit` is a numeric value which limits the maximum number of groups of each question that the function should return

`minRecord` is a numeric value, if number of records of a group is less than minRecord, that group will be ignored

`isPositive` is a boolean value, which indicates whether the function ranks the correlation from 1 to -1 (TRUE) or -1 to 1 (FALSE)

`isReadable` is a boolean value, which indicates whether the function should output the result in a semi-readable manner

###Example
```
grouping <- c("Sex", "Year")
questions <- c("Q1 Change", "Q2 Change", "Q3 Change")
generateCor(grouping, questions, 10, 30, TRUE, TRUE)
```

In this case, the function will first divide the records in to disjoint subsets first.
e.g. Sex = F, Year = 1

Then, the function will calculate correlation coefficients under different combination of questions,
e.g. Q1-Q2, Q1-Q3, Q2-Q3

At the end, the function will check and filter out the groups with highest correlation.