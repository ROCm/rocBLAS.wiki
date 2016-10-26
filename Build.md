## Using CMake build infrastructure 

### Operating Systems

rocBLAS is supported for Linux only. rocBLAS assume ROCM or CUDA has been already installed on your machine, e.g. /opt/rocm/

### CMake Overview

rocBLAS does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects.
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.

## Build dependencies

The rocBLAS library itself contains only one build dependency, but the included test and benchmark programs require several others.  CMake makes it easy to manage dependencies, but they must be compiled beforehand, with the proper environment variables declared to point to them.  The build dependencies include:
* [Boost]( http://www.boost.org/ )
* [GoogleTest]( https://code.google.com/p/googletest/ )
* [CBLAS] (www.netlib.org/blas/)

The rocFFT building may automatically download boost and google test libraries for you. In that case, you may skip these two steps. 

### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, and then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step.

    sudo apt-get install libblas-dev

1. cd BOOST_DIR/boost_1_62_0
2. ./bootstrap.sh
3. b2 -j 4 
4. export BOOST_ROOT=BOOT_DIR/boost_1_62_0

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, you can compile it with the provided native build files (which for Windows are very old)-- but Googletest also comes with its own set of cmakefiles. It is recommended to use the cmakefile to generate the Googletest binaries, especially for the modern Visual Studio versions.  These directions are the same across Windows and Linux.  
When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRTs linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64- and 32- bit libraries with release/debug builds, such that four flavors of gtest are available for cmake to discover.  A directory layout like the following works well.

![googletest layout](Build.img/gtest.layout.png)

### CBLAS setup
Installing CBLAS is super easy on Ubuntu:

* sudo apt-get install libblas-dev

## CMake rocBLAS Configuration

With all of the pre-requisite dependencies downloaded, compiled and set up, CMake automates the creation of build environments in a cross-platform manner, generating native build files for a respective platform. When launched, it inspects the host computer and searches for all the tools, SDKs, libraries, and code necessary to build the project.

CMake ships with several interfaces to help a developer generate native build files. For X/Windows-based systems, CMake has a GUI interface called CMake-gui that incorporates the traditional point-and-click conventions for buttons, list boxes, and search boxes. On linux, cmake-gui is typically installed in a separate package from cmake; search for cmake-gui using the package managers search mechanism. For CLI-based functionality (including CMD from Windows), CMake has a native command-line executable (the GUI is just a wrapper around the command line). The command line executable is useful for scripting purposes, such as might be used with automated and continuous build systems.

The rocBLAS source directory contains the initial CMake files necessary for configuring rocBLAS. In the CMake Window, enter the source code and binary URIs as given in the image below, and select Configure. You can also use the 'Browse Source ...' and "Browse Build..." buttons to navigate to the source root and binary folder. It is recommended to create subdirectories for both the branch being built and the compiler being used.

![rocBLAS initialbuild](Build.img/cmake.config.initial.png)

As you can see from the filesystem layout, the binary files are built outside of the source code tree.  The /bin directory is a sister directory to the rocBLAS source directory, _not a subdirectory_.

![Filesystem build](Build.img/explorer.tree.clblas.png)

Next, click the Configure button, and specify your choice of generator. In this example, 'Visual Studio 10 Win64' generator is selected, which generates a build tree for 64bit AMD64 executables.

![CMake generators](Build.img/cmake.config.compiler.png)

The selected bin directory is descriptive of the generator used, and is convenient to have generated outside of the source tree because it is easy to start a fresh build (just delete the binaries directory). After selecting the generator, CMake examines the system, locating all the project dependencies and properties, which appear in the properties box in RED.

While CMake finishes configuring the projects, it prints messages in the output log visible in the bottom textbox within the GUI; this states that CMake found the rocBLAS libraries. If not, CMake prints in RED text which libraries or header files are missing. This usually implies that the environment variables that CMake uses to find dependencies are not set up properly.  After the Configure button confirms that it can find all dependencies without error, clicking the "Generate" button generates the actual build files into the specified binaries directory.

![CMake generators](Build.img/cmake.config.dependencies.png)

### Debug Options

Debug builds can be done by running cmake with '-DCMAKE_BUILD_TYPE=Debug', or by manually specifying build arguments with 'CFLAGS=MYCFLAGS CXXFLAGS=CFLAGS cmake -DCMAKE_BUILD_TYPE=Debug'.

### Known Issues:

* Because ROCm has bugs, you may not be able to build shared library.





