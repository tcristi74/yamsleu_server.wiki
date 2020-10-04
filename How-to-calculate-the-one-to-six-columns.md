First, we can only calculate the one-to-six rows, for an individual column, after each of these rows have been filled with either an "X" or a value. 

The rule to calculate if the following. First we do a simple sum, ignoring the "X"-ed columns
Then the final calculation is done based on the following thresholds:
* sum between 63 and 69 -> adding 50 points
* sum between 70 and 74 -> adding 60 points
* sum between 75 and 84 -> adding 75 points
* sum between 85 and 89 -> adding 85 points
* sum between 90 and 94 -> adding 110 points
* sum between 95 and 99 -> adding 145 points

here are some examples:
* sum=63 -> Total=113 
* sum=79 -> Total=154


In case each of these rows have an "X" we just do a simple sum, by ignoring the "X-ed columns.
