# Errors

This page explains errors which you can lookup numerically. 

## N101
### "Input data is empty"

This error occurs when the input data is empty. An example of causing the error below:

``` R
example_matrix <- matrix(1:4, nrow = 2)

result <- try(normalize(example_matrix, method = "zscore", epsilon = NULL))

```
## N102
## N103