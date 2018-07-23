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



## Additional notes

* The rocBLAS library is LP64, so rocblas\_int arguments are 32 bit and rocblas\_long
  arguments are 64 bit.

* rocBLAS uses column-major storage for 2D arrays, and 1 based indexing for
  the functions xMAX and xMIN. This is the same as Legacy BLAS and cuBLAS.
  If you need row-major and 0 based indexing (used in C language arrays)
  download the [CBLAS](http://www.netlib.org/blas/#_cblas) file cblas.tgz.
  Look at the CBLAS functions that provide a thin interface to Legacy BLAS. They
  convert from row-major, 0 based, to column-major, 1 based. This is done by
  swapping the order of function arguments. It is not necessary to transpose
  matrices.

* The auxiliary functions rocblas\_set\_pointer and rocblas\_get\_pointer are used
  to set and get the value of the state variable rocblas\_pointer\_mode.
  If rocblas\_pointer\_mode == rocblas\_pointer\_mode\_host then scalar parameters
  must be allocated on the host. If rocblas\_pointer\_mode == rocblas\_pointer\_mode\_device, 
  then scalar parameters must be allocated on the device. 

  There are two types of scalar parameter:
  1. scaling parameters like alpha and beta used in functions like axpy, gemv, gemm
  2. scalar results from functions amax, amin, asum, dot, nrm2

  For scalar parameters like alpha and beta when rocblas\_pointer\_mode == rocblas\_pointer\_mode\_host 
  they can be allocated on the host heap or stack. The kernel launch is asynchronous, and if 
  they are on the heap they can be freed after the return from the kernel launch.
  When rocblas\_pointer\_mode == rocblas\_pointer\_mode\_device they must not be changed till
  the kernel completes.

  For scalar results, when rocblas\_pointer\_mode == rocblas\_pointer\_mode\_host then the function blocks
  the CPU till the GPU has copied the result back to the host. When rocblas\_pointer\_mode == rocblas\_pointer\_mode\_device
  the function will return after the asynchronous launch. Similarly to vector and matrix results, the scalar
  result is only available when the kernel has completed execution. 

## Rules for obtaining the rocBLAS API from Legacy BLAS
1. The Legacy BLAS routine name is changed to lower case, and prefixed by rocblas\_.

2. A first argument rocblas\_handle handle is added to all rocBlas functions.

3. Input arguments are declared with the const modifier.

4. Character arguments are replaced with enumerated types defined in rocblas\_types.h.
   They are passed by value on the host.

5. Array arguments are passed by reference on the device.

6. Scalar arguments are passed by value on the host with the following two exceptions:

  * Scalar values alpha and beta are passed by reference on either the host or
    the device. The rocBLAS functions will check to see it the value is on
    the device. If this is true, it is used, else the value on the host is
    used.

  * Where Legacy BLAS functions have return values, the return value is instead
    added as the last function argument. It is returned by reference on either
    the host or the device. The rocBLAS functions will check to see it the value
    is on the device. If this is true, it is used, else the value is returned
    on the host. This applies to the following functions: xDOT, xDOTU, xNRM2,
    xASUM, IxAMAX, IxAMIN.

7. The return value of all functions is rocblas\_status, defined in rocblas\_types.h. It is
   used to check for errors.


