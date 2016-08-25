This function finds out the distribution of group(s) of participants over different options of a question
###Pre-requisite:
* Install package `ggplot2`

(You can install it by typing `install.packages("ggplot2")` in the console of RStudio

###Usage:
Import `correlation-maxGroupByQuestion.R`, then call

`generatePercentages(rawDF, question, groupings, toGraph)`

where

`rawDf` is a data frame containing all records

`question` is a character variable of column name

`groupings` is a vector of character, which contains the names of questions that can be used to subset the records

`toGraph` is a optional boolean value, which indicates whether a graph representation should be generated (FALSE on default)

###Example
```
generatePercentages(rawdata, "Q20 (Text/week)", c("Sex", "SciBg", "Eng"))
```
Note: toGraph is omitted, so it is FALSE

In this case, the function will call `subsetNCalculate` to divide the records in to disjoint subsets first.

e.g. One of the groups would be Sex = F, SciBg = F, ENG = <5

Then, the `subsetNCalculate` will find out the distribution over different option of Q20:
e.g. 

|Var1|Freq|
|---|---|
|0%|0|
|1 to 20%|4|
|21 to 40%|11|
|41 to 60%|21|
|61 to 80%|41|
|81 to 100%|17|

At the end, the function `generatePercentages` collects the distribution from all groups, converts them into percentage and puts them into a data frame:

|group|0%|1 to 20%|21 to 40%|41 to 60%|61 to 80%|81 to 100%|
|---|---|---|---|---|---|---|
|Sex=F&SciBg=No&Eng=<=4|NA|4.26|11.7|22.34|43.62|18.09|
|Sex=M&SciBg=No&Eng=<=4|NA|10.14|11.59|21.74|39.13|17.39|
|Sex=F&SciBg=Yes&Eng=<=4|0.86|5.17|6.9|22.84|35.34|28.88|
|Sex=M&SciBg=Yes&Eng=<=4|0.96|8.31|12.14|19.49|33.23|25.88|
|Sex=M&SciBg=Yes&Eng=>=5|0.34|7.14|6.12|14.63|35.71|36.05|
|Sex=F&SciBg=Yes&Eng=>=5|0.69|5.09|8.8|15.74|35.65|34.03|
|Sex=F&SciBg=No&Eng=>=5|NA|3.87|5.16|19.35|35.48|36.13|
|Sex=M&SciBg=No&Eng=>=5|2|2|4|10|44|38|

If `toGraph` parameter is set to TRUE, a graph will also be generated:
![](https://dl.dropboxusercontent.com/u/38578127/GERProj/percentageTable.R/graph.png)