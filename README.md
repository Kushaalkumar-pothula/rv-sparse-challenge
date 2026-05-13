# rv-sparse-challenge
Sparse Multiplication Code for RV-Sparse Coding Challenge.

The implementation converts `A` into Compressed Sparse Row (CSR) format on the fly, then uses it to compute the product.

Steps:
1. The function scans `A` row by row in row-major order. For every non-zero element it finds, the value is written into `values[]` and its column index into `col_indices[]`. At the start of each row, `row_ptrs[i]` records the current count of stored elements, acting as an offset into both arrays. After the scan, `row_ptrs[rows]` is set to the total non-zero count `nnz`, closing the last row.

2. With the CSR structure in place, each output element `y[i]` is computed as a dot product over only the non-zeros in row `i` , indexed by the range `[row_ptrs[i], row_ptrs[i+1])`, multiplying each stored value by the corresponding entry in `x`.
