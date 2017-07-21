## Notice : Before reading this Wiki it is assumed you have successfully built rocBLAS as described in [Build rocBLAS libraries and verification code](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Build-rocBLAS-libraries-and-verification-code)

## Dependencies

####  CBLAS and LAPACK
Test code on the host CPU uses [CBLAS](www.netlib.org/blas/) and LAPACK as the reference library to compare results against. gfortran is used to compile LAPACK code. On Ubuntu you can install with the following:
```
sudo apt-get install libblas-dev liblapack-dev
sudo apt-get install gfortran
```
#### Boost
[Boost](http://www.boost.org/) is used in the rocBLAS benchmarks (these are the performance tests). If you do not need to run the benchmarks, you will not need Boost and you can set -DBUILD_CLIENTS_BENCHMARKS=OFF in the Configure step below. 

To install Boost, download source code from [http://www.boost.org/users/download](http://www.boost.org/users/download). Boost  must be compiled by the user.  After extracting into the desired {SOURCE_DIR}, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is specified as /usr/local. You can use an alternative location. You can also get more information by running  ./bootstrap.sh --help  and   ./b2 --help. 
```
cd {SOURCE_DIR}/boost_1_64_0
sudo ./bootstrap.sh --with-toolset=clang --prefix=/usr/local
sudo ./b2 -j`nproc` --with-program_options --with-serialization --with-filesystem --with-system --with-random --with-regex install
export BOOST_ROOT=/usr/local
```
#### Googletest
Tests use the [Googletest](https://code.google.com/p/googletest/) framework. If you do not specify the GTEST_ROOT configuration variable in cmake, then the cmake build system will download and build it's own copy of Googletest. If you specify GTEST_ROOT, that copy of Googletest will be linked instead.

Googletest is provided in source form. If you supply your own Googletest framework, it is recommended that
you compile with the same clang host CPU compiler used to buildir and build separately and sucd tests.  

## Re-configure rocBLAS
It is assumed that you have already built the libraries as described in the wiki on the right hand side panel
[Build rocBLAS libraries and verification code](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Build-rocBLAS-libraries-and-verification-code)

To build the samples, tests, and benchmarks, you need to re-configure using cmake. This can be done with the 
following cmake command. If you are not sure and you want to see available configuration window, use ccmake to replace cmake in the following instructions. 
```
cd ~/repos/rocBLAS/build
rm -rf *
cmake .. -DCMAKE_PREFIX_PATH=~/repos/rocBLAS/build/library-package \
-DCPACK_PACKAGING_INSTALL_PREFIX=/opt/rocm/rocblas \
-DBUILD_SHARED_LIBS=ON  \
-DBUILD_CLIENTS_TESTS=ON \
-DBUILD_CLIENTS_BENCHMARKS=ON \
-DHIP_ROOT=/opt/rocm/hip \
-DBOOST_ROOT=/usr/local \
-DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
-DCMAKE_C_COMPILER=/usr/bin/clang
```

## Build
Build with
```
cd ~/repos/rocBLAS/build
make -j`nproc` VERBOSE=1 2>&1 | tee make.lib.sample.test.benchmark.out
```
## Samples
Samples are in the directory `~/repos/rocBLAS/build/clients-build/samples-build`. To run sample 
```
cd ~/repos/rocBLAS/build/clients-build/samples-build
./example-sscal
```
For example code that calls rocBLAS you can also see the following blog on the right side [Example C code calling rocBLAS routine](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Example-C-code-calling-rocBLAS-routine).

## Google Tests
Run tests with the following:
```
cd ~/repos/rocBLAS/build/clients-build/tests-build/staging
./rocblas-test
```
To run specific tests, use --gtest_filter=match where match is a ':'-separated list of wildcard patterns (called the positive patterns) optionally followed by a '-' and another ':'-separated pattern list (called the negative patterns). For example, run gemv tests with the following:
```
cd ~/repos/rocBLAS/build/clients-build/tests-build/staging
./rocblas-test --gtest_filter=*gemv*
```
## Benchmarks
Benchmarks are in the directory `~/repos/rocBLAS/build/clients-build/benchmarks-build`. To get help information
```
cd ~/repos/rocBLAS/build/clients-build/benchmarks-build
./client -h
```
The following are examples for running particular gemm and gemv benchmark:
```
./client -f gemm -r s -m 1024 -n 1024 -k 1024 --transposeB T
./client -f gemv -m 9216 -n 9216 --lda 9216 --transposeA T
```
For users' convenience, a [python script](https://github.com/RadeonOpenCompute/rocBLAS/tree/develop/clients/benchmarks/perf_script) is provided to perform long time GEMM benchmarking.
Always, you can write your own bash or python script to launch ./client to collect performance data.
 
## Additional notes

#### Incremental build
rocBLAS samples, test, and benchmark, each have their own directory. That means even if you failed to build one of them, you can "cd" to other's dir and build separately and successfully.

#### Know Issues
 * "Failed to unstash changes in:
  '/rocBLAS_BUILD/clients/build/extern/lapack/src/lapack/'.
  You will have to resolve the conflicts manually"
  Solution: rm -rf /rocBLAS_BUILD/clients-build/extern/lapack and then make again
  This bug disappeared after upgrading to lapack 3.7.0.

*(.text+0x192): undefined reference to `boost::program_options::options_description::options_description(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, unsigned int, unsigned int)'
/tmp/tmp.2WpP4vWsHf/client.cpp.host.o: In function `boost::program_options::typed_value<std::vector<int, std::allocator<int> >, char>::name[abi:cxx11]() const':

Solution: rebuilt your boost


