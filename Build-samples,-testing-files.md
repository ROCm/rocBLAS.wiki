### Notice : Before read this article, please read wiki "Build rocBLAS library" first

## Build client-samples
After building rocBLAS library, users can build samples by checking "BUILD_CLIENT_SAMPLES" on cmake-gui. 
Samples do NOT require any Build dependencies discussed in the following section.  

Users are encouraged to read the sample code to see how to call rocBLAS library routine.

## Build dependencies for client-benchmark, client-test (Expert users only)

The rocBLAS library itself and samples do NOT rely on these build dependency, but the included test and benchmark programs require several others. 
This section is for expert users who are familiar with google test and boost.  
CMake makes it easy to manage dependencies, but they must be compiled beforehand, with the proper environment variables declared to point to them.  The build dependencies include:

* [CBLAS, LAPACK] (www.netlib.org/blas/)
* [Boost]( http://www.boost.org/ )
* [GoogleTest]( https://code.google.com/p/googletest/ )

The rocBLAS building may automatically download boost and google test libraries for you. In that case, you may skip these two steps. 

### CBLAS & LAPACK setup
rocBLAS use CBLAS and LAPACK as the gold CPU library to compare against.
Installing them is super easy on Ubuntu:

* sudo apt-get install libblas-dev liblapack-dev

### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, and then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step.


1. cd BOOST_DIR/boost_1_62_0
2. ./bootstrap.sh
3. b2 -j 4 
4. export BOOST_ROOT=BOOT_DIR/boost_1_62_0

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, you can compile it with the provided native build files (which for Windows are very old)-- but Googletest also comes with its own set of cmakefiles. It is recommended to use the cmakefile to generate the Googletest binaries, especially for the modern Visual Studio versions.  These directions are the same across Windows and Linux.  
When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRTs linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64- and 32- bit libraries with release/debug builds, such that four flavors of gtest are available for cmake to discover.  A directory layout like the following works well.

![googletest layout](Build.img/gtest.layout.png)

