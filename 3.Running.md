# Notice
Before reading this Wiki, it is assumed rocBLAS with the client applications has been successfully built as described in [Build rocBLAS libraries and verification code](Build)

### Samples
```
cd [BUILD_DIR]/clients/staging
./example-sscal
```
Example code that calls rocBLAS you can also see the following blog on the right side [Example C code calling rocBLAS routine](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Example-C-code-calling-rocBLAS-routine).

### Unit tests
Run tests with the following:
```
cd [BUILD_DIR]/clients/staging
./rocblas-test
```

To run specific tests, use --gtest_filter=match where match is a ':'-separated list of wildcard patterns (called the positive patterns) optionally followed by a '-' and another ':'-separated pattern list (called the negative patterns). For example, run gemv tests with the following:
```
cd [BUILD_DIR]/clients/staging
./rocblas-test --gtest_filter=*gemv*
```

### Benchmarks
Run bencharmks with the following:
```
cd [BUILD_DIR]/clients/staging
./rocblas-bench -h
```

The following are examples for running particular gemm and gemv benchmark:
```
./rocblas-bench -f gemm -r s -m 1024 -n 1024 -k 1024 --transposeB T
./rocblas-bench -f gemv -m 9216 -n 9216 --lda 9216 --transposeA T
```

For users' convenience, [python scripts](https://github.com/RadeonOpenCompute/rocBLAS/tree/develop/clients/benchmarks/perf_script) are provided to perform benchmarking across a range of values.

### Logging
Three environment variables can be set to enable logging:
1. ROCBLAS_LAYER 
2. ROCBLAS_LOG_TRACE_PATH 
3. ROCBLAS_LOG_BENCH_PATH

ROCBLAS_LAYER is a bit bask as follows:

  * if ROCBLAS_LAYER is not set, there is no logging
  * if ROCBLAS_LAYER is set to 1, then there is trace logging
  * if ROCBLAS_LAYER is set to 2, then there is bench logging
  * if ROCBLAS_LAYER is set to 3, then there is both trace and bench logging

Trace logging outputs a line each time a rocBLAS function is called, the line contains the function name and the values of arguments.

Bench logging outputs a line each time a rocBLAS function is called. The line can be used with the executable rocblas-bench to call the function with the same arguments.

Note that performance will degrade when logging is enabled. The default is the environment variable ROCBLAS_LAYER unset, and no logging.

The default stream for logging output is standard error. If the user sets the environment variable ROCBLAS_LOG_TRACE_PATH to the full path name for a file, the file is opened, and trace logging is streamed to that file. If the environment variable ROCBLAS_LOG_BENCH_PATH is set to the full path name for a file, the file is opened, and bench logging is streamed to that file. If either the trace logging or bench logging file cannot be opened, logging output is streamed to standard error.



