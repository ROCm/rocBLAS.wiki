## Building rocBLAS

1. For instructions to build rocblas library and clients, see [Build rocBLAS libraries and verification code](Build).
2. For an example using rocBLAS see [Example C code calling rocBLAS function](Example-C--code-calling-rocBLAS-routine-with-hipcc-and-or-gnu-compiler).
3. For instructions on how to run/use the client code, see [Build rocBLAS libraries, verification-code, tests and benchmarks](Running).

## Functionality
rocBLAS exports the following [BLAS-like functions](exported-functions) at this time.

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
  to set and get the value of the state variable rocblas\_pointer\_mode. This
  variable is not used, it is added for compatibility with cuBLAS. rocBLAS
  will check if your scalar argument passed by reference is on the device.
  If this is true it will pass by reference on the device, else it passes
  by reference on the host.

