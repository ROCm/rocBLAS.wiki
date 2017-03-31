## Operating Systems

Linux only

## Choose platform

rocBLAS is written with [HiP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP) so it
 can run with [AMD's ROCM](https://radeonopencompute.github.io/)  or NVIDIA's CUDA hardware.

For AMD platform, users can [install ROCM](https://radeonopencompute.github.io/install.html) on Ubuntu with `sudo apt-get install rocm`. The installation can be verified by running `/opt/rocm/hip/bin/hipconfig`. Output should include the following:
```
HIP_PATH     : /opt/rocm/hip
HIP_PLATFORM : hcc
CPP_CONFIG   :  -D__HIP_PLATFORM_HCC__=   -I/opt/rocm/hip/include -I/opt/rocm/hcc/include
```

For NVIDIA platforms, please see the blog on the right side: [Setting up enviroment on NVIDIA platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Setting-up-enviroment-on-NVIDIA-platform). 

## Dependencies

#### CMake 2.8 or later

On Ubuntu you can install [cmake](https://cmake.org/runningcmake/), cmake-gui, and ccmake with the following:
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-gui
sudo apt-get install cmake-curses-gui
```
#### Python 2.7 or later
By default both python2 and python3 are on Ubuntu. You can check the installation with `python -V`
#### PyYAML
On Ubuntu you can install PyYAML with `sudo apt-get install python-yaml`

## Installation

Clone rocBLAS with `git clone https://github.com/RadeonOpenCompute/rocBLAS.git`

Checkout the master branch with the following:
```
cd rocBLAS
git checkout master
cd ..
```

## Configure
Configure using ccmake with the following:
```
mkdir rocBLAS-build
cd rocBLAS-build

ccmake ../rocBLAS -DBUILD_LIBRARY=ON -DBUILD_WITH_TENSILE=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-fPIC
```
This will start the ccmake text interface with EMPTY CACHE. Press the c key to begin configuring your project.
This will show the following options:
```
 BOOST_ROOT                      */opt/boost
 BUILD_CLIENTS                   *ON
 BUILD_CLIENTS_BENCHMARKS        *OFF
 BUILD_CLIENTS_SAMPLES           *OFF
 BUILD_CLIENTS_TESTS             *OFF
 BUILD_LIBRARY                   *ON
 BUILD_SHARED_LIBS               *OFF
 BUILD_WITH_TENSILE              *ON
 CMAKE_INSTALL_PREFIX            */usr/local
 HIP_ROOT                        */opt/rocm/hip
 HIP_ROOT_DIR                    */opt/rocm/hip
 Tensile_DIR                     *Tensile_DIR-NOTFOUND
 Tensile_LOGIC                   *FijiROCm14
 Tensile_MERGE_FILES             *OFF
 Tensile_PRINT_DEBUG             *OFF
 Tensile_REPO                    *https://github.com/RadeonOpenCompute/Tensile.git
 Tensile_ROOT                    *
 Tensile_SHORT_FILENAMES         *OFF
 Tensile_TAG                     *v2.2.0
```
To accept the options press the c key again. This will repeat the options:
```
 BOOST_ROOT                       /opt/boost
 BUILD_CLIENTS                    ON
 BUILD_CLIENTS_BENCHMARKS         OFF
 BUILD_CLIENTS_SAMPLES            OFF
 BUILD_CLIENTS_TESTS              OFF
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
make VERBOSE=1 >& make.out
```
## Libraries and include files

After a successful build libraries `librocblas-hcc.a` and `libTensile.a` will be in the directory `rocBLAS-build/library-package/lib`. To call rocBLAS routines you need to link to both libraries.

The include file `rocblas.h` will be in the directory `rocBLAS-build/library-package/include`.

## Example code
For example code that calls rocBLAS please see the following blog on the right side [Example C code calling rocBLAS routine](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Example-C-code-calling-rocBLAS-routine).

## Additional notes

#### Tensile
[Tensile](https://github.com/RadeonOpenCompute/Tensile) is tool for generating the gemm kernels in rocBLAS. It is an integral part of rocBLAS, and Tensile kernels will be automatically built and included in rocBLAS. The Tensile code is open source and it is a part of 
[Radeon Open Compute](https://github.com/RadeonOpenCompute).


#### Recommended environment variables
It is recommended that the following environment variables be set: HIP_PATH=/opt/rocm/hip, HCC_HOME=/opt/rocm/hcc, PATH=$PATH:/opt/rocm/bin, LD_LIBRARY_PATH=$LD_LIBRARY_PATH:opt/rocm/lib. 

If you are using Bash shell you can do this be adding the following to ~/.bashrc, and then running `source ~/.bashrc`.
```
export HIP_PATH=/opt/rocm/hip
export HCC_HOME=/opt/rocm/hcc
export PATH=$PATH:/opt/rocm/bin

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:opt/rocm/lib
```
Also remember to run the following: `source ~/.bashrc`

#### [ROCM compatible CPU and GPUs](https://radeonopencompute.github.io/hardware.html)

Initially, rocBLAS optimization target is Fiji GPU, but it also runs on Hawaii GPUs.  If users' GPU is Fiji, users do not need to do anything.  If Hawaii, as required by HIP, users need to define an environment variable "ROCM_TARGET=hawaii".

#### Known issues
* "Tensile could not be found because dependency PythonInterp could not be
  found".
  Due to a bug in Tensile, you may need cmake-gui 3.5 and above, though in the cmakefiles it requires 2.8.

* "The C compiler "/opt/rocm/bin/hipcc" is not able to compile a simple test
  program".
Choose Hcc as your C compiler. 

* As shown in [Issue #64](https://github.com/RadeonOpenCompute/rocBLAS/issues/64)
The bug is introduced in ROCM 1.4. You need to change the HIP source file manually, which is  
in  "/opt/rocm/hip/include/hip/hcc_detail/hip_vector_types.h" where
the definition of float2 and other vector types are commented out by "#if 0" in line 35.
Please change "0" to "`__HCC__`". Hope this bug can be fixed in ROCM 1.5

* cmake-gui 2.8 fails, use cmake-gui 3.5 or ccmake

* Check "BUILD_WITH_TENSILE" and build. Later, uncheck it and configure and regenerate on Cmake-gui or ccamke. But tensile still builds. There is bug in CMake Cache. Even you seem to regenerate cmakefile, the cached does not change accordingly. Please go to "library-build/CMakecache.txt" and  change line 21 "BUILD_WITH_TENSILE:UNITIALIZED=ON" to "=OFF".

