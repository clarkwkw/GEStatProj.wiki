The algorithm can search for highly correlated questions based on different grouping.
###Usage:
Import `correlation-bf.R`, then call

`generateCor(grouping, questions, resultLimit, minRecord, isPositive)`

where

`grouping` is a vector of column names, where these columns are used to identify participants' identity

`questions` is a vector of column names, where these columns are questions that may be correlated

`resultLimit` is a numeric value which limits the maximum number of related question that the function should return

`minRecord` is a numeric value, if number of records of a group is less than minRecord, that group will be ignored

`isPositive` is a boolean value, which indicates where the function is finding highly positive correlation or highly negative correlation

###Example
```
grouping <- c("Faculty", "No Science")
questions <- c("Q1 Change", "Q2 Change", "Q3 Change")
generateCor(grouping, questions, 10, 30, TRUE)
```

In this case, the function will exhaust all combination of questions
i.e. Q1 Change - Q2 Change, Q1 Change - Q3 Change, Q2 Change - Q3 Change

Under each combination, the function will exhaust all groupings and its groups to calulate its correlation

i.e. Q1 Change - Q2 Change (Faculty = ART), Q1 Change - Q2 Change (Faculty = MED), Q1 Change - Q2 Change (Faculty = ERG),...

Q1 Change - Q2 Change (No Science = 0), Q1 Change - Q2 Change (No Science = 1), Q1 Change - Q2 Change (No Science = 2),...

If the number of valid records belong to the grouping is less than 30, the correlation will be ignored.

At the end, the 10 highest correlation combination will be returned:

|Col1|Col2|groupCol|groupCol|correlation|numberOfRecord|
|---|---|---|---|---|---|
|Q1Change|Q2Change|NoScience|5|0.3910077|126|
|Q1Change|Q3Change|NoScience|3|0.3951405|217|
|Q1Change|Q3Change|Faculty|BAS|0.4048353|115|
|Q1Change|Q2Change|Faculty|BAS|0.4055693|115|
|Q1Change|Q3Change|Faculty|MED|0.4064143|90|
|Q1Change|Q3Change|Faculty|SSC|0.4230299|107|
|Q1Change|Q2Change|NoScience|2|0.4388918|144|
|Q1Change|Q3Change|NoScience|5|0.4955781|126|
|Q1Change|Q3Change|Faculty|ERG|0.5331114|94|
|Q1Change|Q2Change|Faculty|ART|0.5920004|64|