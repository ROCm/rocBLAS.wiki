

## Operating Systems : Linux only

rocBLAS assume [AMD's ROCM] (https://radeonopencompute.github.io/)  or Nvidia's CUDA has been already installed on your machine. 

ROCM only supports Ubuntu and Fedora. You can install ROCM on Ubuntu by "sudo apt-get install rocm".
By default ROCM will be install in /opt/rocm/. 

## Using CMake build infrastructure 

rocBLAS does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects.
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.
CMake provides a friendly GUI. We recommend users to use the cmake-gui.

## Building HIP from source or using ROCM's HIP

rocBLAS replies on [HIP] (https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/blob/master/docs/markdown/hip_porting_guide.md#porting-a-new-cuda-project%22%20aria-hidden=%22true%22%3E%3Cspan%20aria-hidden=%22true). By default, rocBLAS will automatically download the latest HIP github source code, build HIP from source and use the build HIP. This allows users always to have the latest HIP.

Yet, when installing ROCM, a HIP already comes with ROCM (by default in /opt/rocm/hip, but may not be the latest). Instead of building HIP from source, users can always point rocBLAS to the ROCM's HIP. To do this, users need to manually add an entry named "HIP_ROOT" to point to path "/opt/rocm/hip" on cmake-gui. This will disable building HIP.    


## Building with Cobalt or not

Only the GEMM and TRSM routines in rocBLAS reply on the auto-tuning framework [Cobalt] (https://github.com/clMathLibraries/Cobalt). Other routines do not. 
User can check/uncheck the "BUILD_WITH_COBALT" on cmake-gui to enable/disable Cobalt building. 


## Known issues:

* Because ROCM has bugs, users may not be able to build shared library.