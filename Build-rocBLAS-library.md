## Using CMake build infrastructure 

### Operating Systems : Linux only

rocBLAS assume ROCM or CUDA has been already installed on your machine. 

ROCM only supports Ubuntu and Fedora. You can install ROCM on Ubuntu by "apt-get install rocm".
By default it will be install in /opt/rocm/. 

### CMake Overview

rocBLAS does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects.
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.

## Build dependencies

The rocBLAS library itself contains only one build dependency, but the included test and benchmark programs require several others. 

### Debug Options

Debug builds can be done by running cmake with '-DCMAKE_BUILD_TYPE=Debug', or by manually specifying build arguments with 'CFLAGS=MYCFLAGS CXXFLAGS=CFLAGS cmake -DCMAKE_BUILD_TYPE=Debug'.

### Known Issues:

* Because ROCm has bugs, you may not be able to build shared library.