## Notice : Before reading this Wiki it is assumed you have successfully built the rocBLAS libraries as described in [Build rocBLAS libraries on AMD platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Build-rocBLAS-libraries-o). 

## Dependencies

#### [clang-3.5] (http://clang.llvm.org/)
clang is used to compile host CPU code for tests.
By default, clang-3.5 is installed on Ubuntu.
If not, you can install it with the following: 
```
sudo apt-get install clang-3.5
```
Add symlinks with the following: 
```
cd /usr/bin
sudo ln -s clang-3.5 clang 
sudo ln -s clang++-3.5 clang++
```  
#### [CBLAS](www.netlib.org/blas/) and LAPACK
Test code on the host CPU uses CBLAS and LAPACK as the reference library to compare results against.
gfortran is used to compile LAPACK code. On Ubuntu you can install with the following:
```
sudo apt-get update
sudo apt-get install libblas-dev liblapack-dev
sudo apt-get install gfortran
```
#### [BOOST](http://www.boost.org/)
Boost is used in the rocBLAS tests. To install Boost you need to download source code from [http://www.boost.org/users/download](http://www.boost.org/users/download). Boost  needs to be compiled by the user.  After extracting into the desired {SOURCE_DIR}, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is specified as /usr/local, and the number of cores is -j 2. You can use alternative values. You can also get more information by running  ./bootstrap.sh --help  and   ./b2 --help. 
```
cd {SOURCE_DIR}/boost_1_63_0
./bootstrap.sh --with-toolset=clang --prefix=/usr/local
sudo ./b2 -j 2 --with-program_options --with-serialization --with-filesystem --with-system --with-regex install
export BOOST_ROOT=/usr/local
```
#### [GTEST](https://code.google.com/p/googletest/)
Tests use the Googletest framework. If you do not specify the GTEST_ROOT configuration variable in cmake, then the cmake build system will download and build it's own copy of googletest. If you specify GTEST_ROOT, that copy of googletest will be linked instead.

Googletest is provided in source form. If you supply your own Googletest framework, it is recommended that
you compile with the same clang host CPU compiler used to build tests.  

## Re-configure rocBLAS
It is assumed that you have already built the libraries as described in the wiki on the right hand side panel
[Build rocBLAS libraries on AMD platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Build-rocBLAS-libraries-on-AMD-platform).

To build the samples, tests, and benchmarks, you need to re-configure using cmake. This can be done with the 
following ccmake command:
```
ccmake ../rocBLAS -DBUILD_LIBRARY=ON -DBUILD_WITH_TENSILE=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-fPIC -DBUILD_CLIENTS_BENCHMARKS=ON -DBUILD_CLIENTS_SAMPLES=ON -DBUILD_CLIENTS_TESTS=ON -DBOOST_ROOT=/usr/local -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang
```
This will start the ccmake text interface with options below. Press the c key to start configuring your project.
```
 BUILD_SHARED_LIBS                OFF
 CMAKE_INSTALL_PREFIX             /usr/local
 HIP_ROOT_DIR                     /opt/rocm/hip
 Tensile_DIR                      Tensile_DIR-NOTFOUND
 Tensile_LOGIC                    FijiROCm14
 Tensile_MERGE_FILES              OFF
 Tensile_PRINT_DEBUG              OFF
 Tensile_REPO                     https://github.com/RadeonOpenCompute/Tensile.git
 Tensile_ROOT
 Tensile_SHORT_FILENAMES          OFF
 Tensile_TAG                      v2.2.0
```
This will show the following options. Press the c key to accept the options:
```
 BOOST_ROOT                      */usr/local
 BUILD_CLIENTS                   *ON
 BUILD_LIBRARY                   *ON
 BUILD_WITH_TENSILE              *ON
 HIP_ROOT                        */opt/rocm/hip
 BUILD_SHARED_LIBS                OFF
 CMAKE_INSTALL_PREFIX             /usr/local
 HIP_ROOT_DIR                     /opt/rocm/hip
 Tensile_DIR                      Tensile_DIR-NOTFOUND
 Tensile_LOGIC                    FijiROCm14
 Tensile_MERGE_FILES              OFF
 Tensile_PRINT_DEBUG              OFF
 Tensile_REPO                     https://github.com/RadeonOpenCompute/Tensile.git
 Tensile_ROOT
 Tensile_SHORT_FILENAMES          OFF
 Tensile_TAG                      v2.2.0
```
This will show the following options. Press the c key to accept the options:
```
 BOOST_ROOT                       /usr/local
 BUILD_CLIENTS                    ON
 BUILD_LIBRARY                    ON
 BUILD_SHARED_LIBS                OFF
 BUILD_WITH_TENSILE               ON
 CMAKE_INSTALL_PREFIX             /usr/local
 HIP_ROOT                         /opt/rocm/hip
 HIP_ROOT_DIR                     /opt/rocm/hip
 Tensile_DIR                      Tensile_DIR-NOTFOUND
 Tensile_LOGIC                    FijiROCm14
 Tensile_MERGE_FILES              OFF
 Tensile_PRINT_DEBUG              OFF
 Tensile_REPO                     https://github.com/RadeonOpenCompute/Tensile.git
 Tensile_ROOT
 Tensile_SHORT_FILENAMES          OFF
 Tensile_TAG                      v2.2.0
```
To accept the options and generate your configuration, press the g key.


## Build
Build with
```
make -j VERBOSE=1 >& make.out
```

## Additional notes

#### Incremental build
rocBLAS samples, test, and benchmark, each have their own directory. That means even if you failed to build one of them, you can "cd" to other's dir and build separately and successfully.

#### Know Issues
 * "Failed to unstash changes in:
  '/rocBLAS_BUILD/clients-build/extern/lapack/src/lapack/'.
  You will have to resolve the conflicts manually"
  Solution: rm -rf /rocBLAS_BUILD/clients-build/extern/lapack and then make again
  Yet, this bug disappeared after we upgrade to lapack 3.7.0


