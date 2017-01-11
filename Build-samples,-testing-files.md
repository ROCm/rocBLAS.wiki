## Notice : Before reading this article, please read wiki page "[Build rocBLAS library](Build-rocBLAS-library.md)" first on the right side. Before your proceed, you must have already build rocblas library successfully.
The rocBLAS library itself and rocBLAS samples do NOT have external build dependencies demonstrated here, but the rocBLAS test and benchmark programs do have.

rocBLAS samples, test and benchmark each have their own directory. That means even if you failed to build one of them, you can "cd" to other's dir and build separately and successfully.  

## Building client-samples
After building rocBLAS library, users can build samples by check"BUILD_CLIENTS_SAMPLES=ON" in cmake or make sure this button is checked in cmake-gui if you are using cmake-gui.
Samples do NOT require any build dependencies discussed in the following section.  

Users are encouraged to read the sample code as an illustration for how to call rocBLAS library routines.

# Build dependencies for benchmark, test
* benchmark, users need to check "BUILD_CLIENTS_BENCHMARKS=ON"
* test, users need to check "BUILD_CLIENTS_TESTS=ON" (expert user only)
 
This section is for expert users familiar with managing dependencies.  The CMake can make it easy to manage dependencies by
by automatically downloading and building them for you.  If you wish to use pre-compiled dependencies, you can
specify to the build system where those dependencies are by defining the following cmake variables:

* Recommend [clang-3.5] (http://clang.llvm.org/) as the host compiler 
* [BOOST_ROOT](http://www.boost.org/)
* [GTEST_ROOT](https://code.google.com/p/googletest/)
* [LAPACK_ROOT](www.netlib.org/blas/)


### clang-3.5
Choose clang as your host compiler in cmake-gui or ccmake. 
By default, clang-3.5 should be already installed on your Ubuntu.
If not, you can install it with: "sudo apt-get install clang-3.5". Add
symlinks with: "cd /usr/bin; sudo ln -s clang-3.5 clang", 
"cd /usr/bin; sudo ln -s clang++-3.5 clang++"  

### CBLAS & LAPACK setup
rocBLAS use CBLAS and LAPACK as the reference CPU library to compare results against.
Pre-installing is super easy on Ubuntu, otherwise the cmake build system will do it for you:

* sudo apt install libblas-dev liblapack-dev

gfortran is used to compile LAPACK code. On Ubuntu you can install gfortran with

* sudo apt-get install gfortran

### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The
 following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to
 subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is the your specified installed boost directory on your machine. If you do not specify, it is /usr/local/ by default. But please make sure. 

1. cd {SOURCE_DIR}/boost_1_62_0
2. ./bootstrap.sh --with-toolset=clang --prefix={INSTALL_DIR} (please --help to see more)
3. sudo ./b2 -j $(cores)  --with-program_options --with-serialization --with-filesystem --with-system --with-regex install
4. export BOOST_ROOT={INSTALL_DIR}

### Googletest setup (only recommended for expert users)
Test relies on Googletest framework. Test is linked with cblas/lapack and supposed to be run very long time. 

Googletest is provided in source form, and the recommendation from  project maintainers is for dependent projects to
compile the googletest library with the same compiler they plan to compile their own projects.  The rocBLAS library will
attempt to download and build it's own copy of googletest by default, but if the GTEST_ROOT cmake configuration variable is
supplied during cmake configuration time, that copy of googletest will be linked instead.

### Know Issues
 * "Failed to unstash changes in:
  '/rocBLAS_BUILD/clients-build/extern/lapack/src/lapack/'.
  You will have to resolve the conflicts manually"
  Solution: rm -rf /rocBLAS_BUILD/clients-build/extern/lapack and then make again

* rocBLAS GEMM call Tensile. Since Tensile has bugs, the rocBLAS GEMM result is not correct and cannot pass google tests. 

