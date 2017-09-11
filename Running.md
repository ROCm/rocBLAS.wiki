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

