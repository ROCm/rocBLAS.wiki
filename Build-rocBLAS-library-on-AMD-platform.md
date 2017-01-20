## Operating Systems : Linux only

rocBLAS is written with HiP so it
 can run with [AMD's ROCM] (https://radeonopencompute.github.io/)  or NVIDIA's CUDA hardware installed on your machine.

## Choose platform

For AMD platform, users can install ROCM on Ubuntu with `sudo apt-get install rocm`.

For NVIDIA platform, please see the blog "Setting up enviroment on NVIDIA platform" on the right side first. 

Notice: you will need to choose platform on cmake-gui or ccmake later. 

## Using CMake build infrastructure

rocBLAS does not provide Microsoft Visual Studio project files, makefiles, or other native build infrastructure. Instead,
it uses CMake as a 'master' build system to generate native build files for a platform.  
* **NOTE**: CMake is similar to the autoconf tool 'configure', but with cross-platform features.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.
CMake provides a GUI, and we recommend users to use the cmake-gui to help configure build-time variables.  If you are in
an environment where you cannot enable cmake-gui (such as ssh), you can run ccmake. Read this
[ccmake article] (https://cmake.org/runningcmake/) for more details.

On Ubuntu you can install cmake and cmake-gui with: "sudo apt-get install cmake", "sudo apt-get install cmake-gui"


## Building HIP from source or using ROCM's HIP

rocBLAS is written with [HIP] (https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/). The cmake code will try to
automatically download the latest HIP github source code, build it from source and link it. This allows users to always
to use the latest HIP.
    Check "BUILD_WITH_TENSILE" and build. Later, uncheck it and configure and regenerate on Cmake-gui or ccamke. But tensile still builds.


However, HIP comes with ROCM when installed with a package manager (by default into /opt/rocm/hip). Instead of building
HIP from source, users can point rocBLAS to ROCM's pre-installed HIP. To do this, users manually add an entry definition
named "HIP_ROOT" into cmake configuration with it pointing to the hip path "/opt/rocm/hip" . This disables rocBLAS building
HIP.  One can refer to the [Jenkinsfile](https://github.com/clMathLibraries/rocBLAS/blob/master/Jenkinsfile) located in
the root of the rocBLAS repository for an example of a script driven build instructions

## Environment variables
Make the following changes to environment variables, for example, if you are using Bash shell, add the following to ~/.bashrc
```
export HIP_PATH=/opt/rocm/hip
export HCC_HOME=/opt/rocm/hcc
export PATH=$PATH:/opt/rocm/bin

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:opt/rocm/lib

```
Next run "source ~/.bashrc" and verify your ROCM stack by "/opt/rocm/hip/bin/hipconfig"

## Building with Tensile or not

Only the L3 routines GEMM and TRSM routines rely on the auto-tuning framework [Tensile] (https://github.com/clMathLibraries/Tensile).
Other routines do not.  Users can check/uncheck the "BUILD_WITH_TENSILE" button on cmake-gui to enable/disable Tensile building.
* Tips:
Tensile is included in rocBLAS as an external project and linked to rocBLAS as an external library.
Building with Tensile is time-consuming. If any changes other than Tensile and you need to rebuild rocBLAS libraray, 
"cd library-build" and "make".  Then only the rocblas library will be rebuild. 

## Required CPU and AMD GPUs:
[ROCM compatible CPU and GPUs](https://radeonopencompute.github.io/install.html)

Initially, rocBLAS optimization target is Fiji GPU, but runs on Hawaii GPUs too.  If users' GPU is Fiji, users do not need
to do anything.  If Hawaii, as required by HIP, users need to define an environment variable "ROCM_TARGET=hawaii".


## Known issues:
* There are bugs in the ROCm compiler stack that prevent users from running with shared libraries (as of ROCm v1.3). (You maybe able to get *.so but it will crash in the runtime).  Static libraries are available.
* With the Tensile build enabled, the library total build time is over 1 hour on a 8-core Intel CPU with parallel building, because Tensile generates many *.cpp files. Disabling Tensile, the build time should be finished in minutes. 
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

