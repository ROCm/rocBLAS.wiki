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
If not, you can install it with: 
```
sudo apt-get install clang-3.5
```
Add symlinks with: 
```
cd /usr/bin
sudo ln -s clang-3.5 clang 
sudo ln -s clang++-3.5 clang++
```  
### CBLAS & LAPACK setup
Testing code in rocBLAS uses CBLAS and LAPACK on the CPU as the reference library to compare results against.
gfortran is used to compile LAPACK code. On Ubuntu you can install with:
```
sudo apt-get update
sudo apt-get install libblas-dev liblapack-dev
sudo apt-get install gfortran
```
### Boost setup
Boost is used in the rocBLAS tests. To install Boost you need to download source code from [http://www.boost.org/users/download](http://www.boost.org/users/download). Boost  needs to be compiled by the user.  After extracting into the desired {SOURCE_DIR}, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is specified as /usr/local, and the number of cores is -j 2. You can use alternative values. You can also get more information by running  ./bootstrap.sh --help  and   ./b2 --help. 
```
cd {SOURCE_DIR}/boost_1_63_0
./bootstrap.sh --with-toolset=clang --prefix=/usr/local
sudo ./b2 -j 2 --with-program_options --with-serialization --with-filesystem --with-system --with-regex install
export BOOST_ROOT=/usr/local
```
### Googletest setup (only recommended for expert users)
Test relies on Googletest framework. Test is linked with cblas/lapack and supposed to be run very long time. 

Googletest is provided in source form, and the recommendation from  project maintainers is for dependent projects to
compile the googletest library with the same compiler they plan to compile their own projects.  The rocBLAS library will
attempt to download and build it's own copy of googletest by default, but if the GTEST_ROOT cmake configuration variable is
supplied during cmake configuration time, that copy of googletest will be linked instead.

### Building rocBLAS
Clone rocBLAS from: [https://github.com/RadeonOpenCompute/rocBLAS](https://github.com/RadeonOpenCompute/rocBLAS) and build with:
```
mkdir repo
cd repo
git clone https://github.com/RadeonOpenCompute/rocBLAS.git
mkdir rocBLAS-build
cd rocBLAS-build
ccmake ../rocBLAS -DHIP_ROOT=/opt/rocm/hip -DBOOST_ROOT=/usr/local -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_BUILD_TYPE=Release
```
In ccmake configure with:

 BOOST_ROOT                      */usr/local                                                  
 BUILD_CLIENTS                   *ON                                                          
 BUILD_LIBRARY                   *ON                                                          
 BUILD_SHARED_LIBS               *OFF                                                         
 BUILD_WITH_TENSILE              *ON                                                          
 CMAKE_INSTALL_PREFIX            */usr/local                                                  
 HIP_ROOT                        */opt/rocm/hip                                               
 HIP_ROOT_DIR                    */opt/rocm/hip                                               
 Tensile_LOGIC                   *FijiROCm14                                                  
 Tensile_MERGE_FILES             *OFF                                                         
 Tensile_PRINT_DEBUG             *OFF                                                         
 Tensile_ROOT                    *                                                            
 Tensile_SHORT_FILENAMES         *OFF  

and

  BUILD_CLIENTS_BENCHMARKS        *ON                                                          
 BUILD_CLIENTS_SAMPLES           *ON                                                          
 BUILD_CLIENTS_TESTS             *ON                                                          
 Tensile_DIR                     *Tensile_DIR-NOTFOUND                                        
 Tensile_REPO                    *https://github.com/RadeonOpenCompute/Tensile.git            
 Tensile_TAG                     *develop                                                     
 BOOST_ROOT                       /usr/local                                                  
 BUILD_CLIENTS                    ON                                                          
 BUILD_LIBRARY                    ON                                                          
 BUILD_SHARED_LIBS                OFF                                                         
 BUILD_WITH_TENSILE               ON                                                          
 CMAKE_INSTALL_PREFIX             /usr/local                                                  
 HIP_ROOT                         /opt/rocm/hip                                               
 HIP_ROOT_DIR                     /opt/rocm/hip                                               
 Tensile_LOGIC                    FijiROCm14                                                  
 Tensile_MERGE_FILES              OFF                                                         
 Tensile_PRINT_DEBUG              OFF                                                         
 Tensile_ROOT                                                                                 
 Tensile_SHORT_FILENAMES          OFF   

Then build with
```
make -j
```



### Know Issues
 * "Failed to unstash changes in:
  '/rocBLAS_BUILD/clients-build/extern/lapack/src/lapack/'.
  You will have to resolve the conflicts manually"
  Solution: rm -rf /rocBLAS_BUILD/clients-build/extern/lapack and then make again
  Yet, this bug disappeared after we upgrade to lapack 3.7.0


