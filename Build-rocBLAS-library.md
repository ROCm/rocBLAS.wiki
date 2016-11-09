

## Operating Systems : Linux only

rocBLAS assume [AMD's ROCM] (https://radeonopencompute.github.io/)  or Nvidia's CUDA has been already installed on your machine. 

ROCM only supports Ubuntu and Fedora. Users can install ROCM on Ubuntu by "sudo apt-get install rocm".
By default ROCM will be install in /opt/rocm/. 

## Using CMake build infrastructure 

rocBLAS does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects.
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.
CMake provides a friendly GUI. We recommend users to use the cmake-gui.

In case you cannot enable cmake-gui. You can run ccmake. Read this [ccmake article] (https://cmake.org/runningcmake/) for more details.

## Building HIP from source or using ROCM's HIP

rocBLAS relies on [HIP] (https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/). By default, rocBLAS will automatically download the latest HIP github source code, build HIP from source and use the build HIP. This allows users always to have the latest HIP.

Yet, when installing ROCM, a HIP already comes with ROCM (by default in /opt/rocm/hip, a stable version, but may not be the latest). Instead of building HIP from source, users can always point rocBLAS to the ROCM's HIP. To do this, users need to manually add an entry named "HIP_ROOT" on cmake-gui and let it point to path "/opt/rocm/hip" . This will disable building HIP.    


## Building with Cobalt or not

Only the GEMM and TRSM routines in rocBLAS reply on the auto-tuning framework [Cobalt] (https://github.com/clMathLibraries/Cobalt). Other routines do not. 
Users can check/uncheck the "BUILD_WITH_COBALT" button on cmake-gui to enable/disable Cobalt building. 

## CMake rocBLAS Configuration

With all of the pre-requisite dependencies downloaded, compiled and set up, CMake automates the creation of build environments in a cross-platform manner, generating native build files for a respective platform. When launched, it inspects the host computer and searches for all the tools, SDKs, libraries, and code necessary to build the project.

CMake ships with several interfaces to help a developer generate native build files. For X/Windows-based systems, CMake has a GUI interface called CMake-gui that incorporates the traditional point-and-click conventions for buttons, list boxes, and search boxes. On linux, cmake-gui is typically installed in a separate package from cmake; search for cmake-gui using the package managers search mechanism. For CLI-based functionality (including CMD from Windows), CMake has a native command-line executable (the GUI is just a wrapper around the command line). The command line executable is useful for scripting purposes, such as might be used with automated and continuous build systems.

The rocBLAS source directory contains the initial CMake files necessary for configuring rocBLAS. In the CMake Window, enter the source code and binary URIs as given in the image below, and select Configure. You can also use the 'Browse Source ...' and "Browse Build..." buttons to navigate to the source root and binary folder. 

After selecting the generator, CMake examines the system, locating all the project dependencies and properties, which appear in the properties box in RED.

While CMake finishes configuring the projects, it prints messages in the output log visible in the bottom textbox within the GUI; this states that CMake found the rocBLAS libraries. If not, CMake prints in RED text which libraries or header files are missing. This usually implies that the environment variables that CMake uses to find dependencies are not set up properly.  After the Configure button confirms that it can find all dependencies without error, clicking the "Generate" button generates the actual build files into the specified binaries directory.

## Required GPUs: [ROCM compatible GPUs](https://radeonopencompute.github.io/install.html)

Initially, rocBLAS optimization target is Fiji GPU, but runs on Hawaii GPUs too. 
If users' GPU is Fiji, users do not need to do anything. 
If Hawaii, as required by HIP, users need to define an environment variable
"ROCM_TARGET=hawaii".

## Known issues:

* Because ROCM has bugs, users may not be able to build shared library.
* Cannot find "/include" in building. That is a CMakefile bugs. Temporary solution: go to the directory containing / and "sudo mkdir include" on Ubuntu.
* Starting from ROCM-1.3. HIP changes the layout. Instead of including `<hip_runtime.h>` , users have to include `<hip/hip_runtime.h>`
* With Cobalt building enabled, the totally building library time is around 1hours on a 8-core Intel CPU with parallel building. Because Coblat has many *.cpp files. Without Cobalt, the building time should be finished in minutes. 