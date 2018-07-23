## Build dependencies and library (no client) using install.sh

The install.sh script can be used to build the dependencies and the rocBLAS library. 
Common uses of install.sh are in the table below.

| install.sh_command | description |
| ------------------ | ----------- |
| `./install.sh -h` | Help information. |
| `./install.sh -d` | Build dependencies and library in your local directory. The -d flag only needs to be used once. For subsequent invocations of install.sh it is not necessary to rebuild the dependencies. |
| `./install.sh` | Build library in your local directory. It is assumed dependencies have been built |
| `./install.sh -i` | Build library, then build and install rocBLAS package. You will be prompted for sudo access. It is expected that if you want to install for all users you use the -i flag. If you want to keep rocBLAS in your local directory, you do not need the -i flag. |


## Build library and client using install.sh

The install.sh script can be used to build the rocBLAS library and client. The client contains executables
in the table below. 

| executable name | description |
| --------------- | ----------- |
| rocblas-test    | runs Google Tests to test the library |
| rocblas-bench   | executable to benchmark or test individual functions |
| example-sscal   | example C code calling rocblas_sscal function |

Note that the client requires additional dependencies not needed by the library. These
include boost, lapack, googletest. Below are common uses of install.sh to build the 
dependencies, library, and client

| install.sh_command | description |
| ------------------ | ----------- |
| `./install.sh -h`  | Help information. |
| `./install.sh -dc` | Build dependencies, library, and client in your local directory. The -d flag only needs to be used once. For subsequent invocations of install.sh it is not necessary to rebuild the dependencies. |
| `./install.sh -c` | Build library and client in your local directory. It is assumed the dependencies have been built. |
| `./install.sh -idc` | Build dependencies, build the library, build the client, then build and install the rocBLAS package. You will be prompted for sudo access. It is expected that if you want to install for all users you use the -i flag. If you want to keep rocBLAS in your local directory, you do not need the -i flag. |
| `./install.sh -ic` | Build and install rocBLAS package, and build the client. You will be prompted for sudo access. It is expected that if you want to install for all users you use the -i flag. If you want to keep rocBLAS in your local directory, you do not need the -i flag. |




## Dependencies For Building Library

#### CMake 3.5 or later
The build infrastructure for rocBLAS is based on [Cmake](https://cmake.org/) v3.5.  This is the version of cmake available on ROCm supported platforms.  If you are on a headless machine without the x-windows system, we recommend using **ccmake**; if you have access to X-windows, we recommend using **cmake-gui**.

Install one-liners cmake:
* Ubuntu: `sudo apt install cmake-qt-gui`
* Fedora: `sudo dnf install cmake-gui`

#### Python 2.7
By default both python2 and python3 are on Ubuntu. You can check the installation with `python -V`.
Python is used in Tensile, and Tensile is part of rocBLAS. To build rocBLAS the default version of Python
must be Python 2.7, not Python 3.

#### Python-yaml
PyYAML files contain training information from Tensile that is used to build gemm kernels in rocBLAS

Install one-liners PyYAML:
* Ubuntu: `sudo apt install python2.7 python-yaml`
* Fedora: `sudo dnf install python PyYAML`

#### gfortran
gfortran is not required for building rocBLAS library *.so. But client requires Lapack and Lapack is a Fortran Library. Numerous libraries require gfortran. So it is always good to install gfortran even you may not need it.  
*Ubuntu
`apt-get update`

`apt-get install gfortran`

*Fedora
`yum install gcc-gfortran`


## Build Library Using Individual Commands
The rocBLAS library uses [Tensile](https://github.com/ROCmSoftwarePlatform/Tensile), which supplies the high-performance implementation of xGEMM.  Tensile is downloaded by cmake during library configuration and automatically configured as part of the build, so no further action is required by the user to set it up.  


#### Configure and build steps
The rocBLAS library contains both host and device code, so the HCC compiler must be specified during cmake configuration to properly initialize build tools.  Example steps to build rocBLAS:

```bash
mkdir -p [ROCBLAS_BUILD_DIR]/release
cd [ROCBLAS_BUILD_DIR]/release
# Default install location is in /opt/rocm, define -DCMAKE_INSTALL_PREFIX=<path> to specify other
# Default build config is 'Release', define -DCMAKE_BUILD_TYPE=<config> to specify other
CXX=/opt/rocm/bin/hcc cmake [ROCBLAS_SOURCE]
make -j$(nproc)
sudo make install # sudo required if installing into system directory such as /opt/rocm
```

## Additional dependencies only necessary for rocBLAS clients
The unit tests and benchmarking applications in the client introduce the following dependencies:
1.  [boost](http://www.boost.org/)
2.  [lapack](https://github.com/Reference-LAPACK/lapack-release)
  * lapack itself brings a dependency on a fortran compiler
3.  [googletest](https://github.com/google/googletest)

Linux distros typically have an easy installation mechanism for boost through the native package manager.

* Ubuntu: `sudo apt install libboost-program-options-dev`
* Fedora: `sudo dnf install boost-program-options`

Unfortunately, googletest and lapack are not as easy to install.  Many distros do not provide a googletest package with pre-compiled libraries, and the lapack packages do not have the necessary cmake config files for cmake to configure linking the cblas library.  rocBLAS provide a cmake script that builds the above dependencies from source.  This is an optional step; users can provide their own builds of these dependencies and help cmake find them by setting the CMAKE_PREFIX_PATH definition.  The following is a sequence of steps to build dependencies and install them to the cmake default /usr/local.

#### (optional, one time only)

```bash
mkdir -p [ROCBLAS_BUILD_DIR]/release/deps
cd [ROCBLAS_BUILD_DIR]/release/deps
ccmake -DBUILD_BOOST=OFF [ROCBLAS_SOURCE]/deps   # assuming boost is installed through package manager as above
make -j$(nproc) install
```

## Build Library + Tests + Benchmarks + Samples Using Individual Commands

Once dependencies are available on the system, it is possible to configure the clients to build.  This requires a few extra cmake flags to the library cmake configure script. If the dependencies are not installed into system defaults (like /usr/local ), you should pass the CMAKE_PREFIX_PATH to cmake to help find them.
* `-DCMAKE_PREFIX_PATH="<semicolon separated paths>"`
```bash
# Default install location is in /opt/rocm, use -DCMAKE_INSTALL_PREFIX=<path> to specify other
CXX=/opt/rocm/bin/hcc cmake -DBUILD_CLIENTS_TESTS=ON -DBUILD_CLIENTS_BENCHMARKS=ON -DBUILD_CLIENTS_SAMPLES=ON [ROCBLAS_SOURCE]
make -j$(nproc)
sudo make install   # sudo required if installing into system directory such as /opt/rocm
```

## CUDA build errata
rocBLAS is written with HiP kernels, so it should build and run on CUDA platforms.  However, currently the cmake infrastructure is broken
with a CUDA backend.  However, a BLAS marshalling library that presents a common interface for both ROCm and CUDA backends can be found with [hipBLAS](https://github.com/ROCmSoftwarePlatform/hipBLAS).

## Common build problems

* **Issue:** "Tensile could not be found because dependency Python Interp could not be
  found".

   **Solution:** Due to a bug in Tensile, you may need cmake-gui 3.5 and above, though in the cmakefiles it requires 2.8.

* **Issue:** HIP (/opt/rocm/hip) was built using hcc 1.0.xxx-xxx-xxx-xxx, but you
  are using /opt/rocm/hcc/hcc with version 1.0.yyy-yyy-yyy-yyy from hipcc.
  (version does not match) . Please rebuild HIP including cmake or update HCC_HOME variable.

   **Solution:** Download HIP from github and use hcc to [build from source](https://github.com/ROCm-Developer-Tools/HIP/blob/master/INSTALL.md) and then use the build HIP instead of /opt/rocm/hip one or singly overwrite the new build HIP to this location.

* **Issue:** For Carrizo - HCC RUNTIME ERROR: Fail to find compatible kernel

  **Solution:** Add the following to the cmake command when configuring: -DCMAKE_CXX_FLAGS="--amdgpu-target=gfx801"

* **Issue:** For MI25 (Vega10 Server) - HCC RUNTIME ERROR: Fail to find compatible kernel

  **Solution:** export HCC_AMDGPU_TARGET=gfx900

* **Issue:**
  Could not find a package configuration file provided by "ROCM" with any of
  the following names:

    ROCMConfig.cmake

    rocm-config.cmake

  **Solution:** Install [ROCm cmake modules](https://github.com/RadeonOpenCompute/rocm-cmake)
