# Errors
## Understanding Errors:
Errors defined below are **not** errors called by R, but are errors called by the Rust backend of DeepCorr (this awesome library). You will know you have "tripped" a DeepCorr error as you are alerted in your R console with an error code and a link explaining the error. The code will be a character (e.g., N, K, D, C) following by a three digit number, heavily inspired by the Rust error handling system. 

The letter indicates what part of DeepCorr experience the error:
- **N** >> [Normalisation](https://github.com/mosaic-rs/DeepCorr/wiki/Errors#normalisation-errors)
- **K** >> [Clustering](https://github.com/mosaic-rs/DeepCorr/wiki/Errors#clustering-errors)
- **T** >> [Tensors](https://github.com/mosaic-rs/DeepCorr/wiki/Errors#tensor-errors)
- **D** >> [Deep Learning](https://github.com/mosaic-rs/DeepCorr/wiki/Errors#deep-learning-errors)
- **C** >> [Canonical Correlation Analysis](https://github.com/mosaic-rs/DeepCorr/wiki/Errors#canonical-correlation-analyis-errors)

## Normalisation Errors

### N101
#### "Input data is empty"

This error occurs when the input data is empty. An example of causing the error below:

``` R
example_matrix <- matrix(1:4, nrow = 2)

result <- try(normalize(example_matrix, method = "zscore", epsilon = NULL))

```

This returns error N101. To resolve this error, ensure you are not passing an empty matrix as seen above.

### N102
#### "Zero-magnitude vector found at row {0}"

This error occurs where every element in a matrix row is zero. This error is most common with Cosine normalisation. An example of tripping the error:

``` R
zero_row_matrix <- matrix(c(1, 0, 3, 0), nrow = 2)

result <- try(normalize(zero_row_matrix, method = "cosine", epsilon = NULL))
```

This returns error N102. To resolve this error, ensure there is at least one value > 0 per row of your matrix. This error is usually handled automatically by the epsilon. 

_**Note:** DeepCorr is a rust-based program which is zero-indexed, unlike R which is one-indexed. If you are using DeepCorr in R, the row number the error message cites will appear to be one less than it is. For example, if it says error on row **1**, it is in fact an error on row **2**_

### N103
#### "Invalid Normalisation Method"

This error occurs when you try to run a normalisation function which does not exist. An example of tripping the error:

``` R
example_matrix <- matrix(c(1, 8, 3, 2), nrow = 2)

result <- try(normalize(example_matrix, method = "fake_method", epsilon = NULL))
```
This returns error N103. To resolve this error, ensure you are calling a normalisation method handled by DeepCorr. Current normalisation methods are:
- Z-Score
- Min Max
- Cosine
- (Updated 17/04/26)

Call those methods as such:

```R
example_matrix <- matrix(c(1, 8, 3, 2), nrow = 2)

# zscore
zscore_result <- try(normalize(example_matrix, method = "zscore", epsilon = NULL))

# minmax
minmax_result <- try(normalize(example_matrix, method = "minmax", epsilon = NULL))

# cosine
cosine_result <- try(normalize(example_matrix, method = "cosine", epsilon = NULL))
```

## Tensor Errors

### T101
#### "Input data is empty"

This error occurs when the input data is empty.
__Fix coming soon...__

