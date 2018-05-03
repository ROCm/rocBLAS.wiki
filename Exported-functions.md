## Exported BLAS functions

## rocBLAS includes the following auxiliary functions
| Function name |
| --- |
| rocblas\_create\_handle |
| rocblas\_destroy\_handle |
| rocblas\_add\_stream |
| rocblas\_set\_stream |
| rocblas\_get\_stream |
| rocblas\_set\_pointer_mode |
| rocblas\_get\_pointer_mode |
| rocblas\_set\_vector |
| rocblas\_get\_vector |
| rocblas\_set\_matrix |
| rocblas\_get\_matrix |

## rocBLAS includes the following Level 1, 2, and 3 functions

#### Level 1
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocblas\_Xscal | x | x | | | |
| rocblas\_Xcopy | x | x | | | |
| rocblas\_Xdot |  x | x | | | |
| rocblas\_Xswap | x | x | | | |
| rocblas\_Xaxpy | x | x | | | x |
| rocblas\_Xasum | x | x | | | |
| rocblas\_Xnrm2 | x | x | | | |
| rocblas\_iXamax | x | x | | | |
| rocblas\_iXamin | x | x | | | |


#### Level 2
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocblas\_Xgemv | x | x | | | |
| rocblas\_Xger | x | x | | | |
| rocblas\_Xsyr | x | x | | | |


#### Level 3
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocblas\_Xtrtri | x | x | | | |
| rocblas\_Xtrtri_batched | x | x | | | |
| rocblas\_Xtrsm | x | x | | | |
| rocblas\_Xgemm | x | x | | | x |
| rocblas\_Xgemm_strided_batched | x | x | | | x |
| rocblas\_Xgeam | x | x | | | |
