## Dependencies

1. ROCM, rocBLAS runs on the ROCM platform.
    * Instructions to install and verify installation are at
   [ROCM](https://radeonopencompute.github.io/install.html).

2. [clang](http://clang.llvm.org/), used to compile host CPU code:
    * Check or verify installation with the command `clang --version`.
    * Add symlinks to clang in ROCM with the following commands:
```
      sudo ln -s /opt/rocm/hcc/bin/clang /usr/bin/clang
      sudo ln -s /opt/rocm/hcc/bin/clang++ /usr/bin/clang++
```
3. CMake 2.8 or later.
    * Check or verify installation with the command `cmake --version`.
    * Install on Ubuntu with the following commands:
```
      sudo apt-get update
      sudo apt-get install cmake
```

4. Python 2.7 (not Python 3)
    * Check or verify installation with the command `python -V`
    * Instructions for install are at [Python](https://www.python.org).

5. PyYAML
    * You can check if PyYAML is installed by opening a Python prompt and seeing if the following
      command runs successfully: `import yaml`
    * Install on Ubuntu with `sudo apt-get install python-yaml`

## Single Command to download, configure, build, install

The following single command will download, configure, build, and install rocBLAS.
Multiple individual commands can also be run, and they are given in the next section. Running the
individual commands may be a better option if you are not familiar with rocBLAS.

```
mkdir -p ~/repos && cd ~/repos && \
git clone -b master https://github.com/ROCmSoftwarePlatform/rocBLAS.git && \
mkdir -p ~/repos/rocBLAS/build && cd ~/repos/rocBLAS/build && \
cmake .. -DBUILD_SHARED_LIBS=ON \
-DCMAKE_PREFIX_PATH=~/repos/rocBLAS/build/library-package \
-DCPACK_PACKAGING_INSTALL_PREFIX=/opt/rocm/rocblas \
-DHIP_ROOT=/opt/rocm/hip && \
make -j`nproc`
```

After successfully running the above command rocBLAS will be installed in
~/repos/rocBLAS/build/library-package.
You can verify the installation by running a sample with the following:

```
cd ~/repos/rocBLAS/build/clients-build/samples-build
./example-sscal
```

## Individual commands for download, configure, and build

#### Download

Clone rocBLAS with the following commands. It is assumed you will clone
into the directory ~/repos, but you can choose to clone into any
directory of your choice.
```
mkdir -p ~/repos; cd ~/repos
git clone -b master https://github.com/ROCmSoftwarePlatform/rocBLAS.git
```

#### Configure
Configure using cmake with the following commands:
```
mkdir ~/repos/rocBLAS/build; cd ~/repos/rocBLAS/build
cmake .. -DBUILD_SHARED_LIBS=ON \
-DCMAKE_PREFIX_PATH=~/repos/rocBLAS/build/library-package \
-DCPACK_PACKAGING_INSTALL_PREFIX=/opt/rocm/rocblas \
-DHIP_ROOT=/opt/rocm/hip
```

#### Build and install
Build and install with the following commands:
```
cd ~/repos/rocBLAS/build
make -j`nproc` VERBOSE=1 2>&1 | tee make.lib.out
```

## Libraries, include files, verification and example

#### Libraries and include file
After a successful running the above commands the library `librocblas-hcc.so`
will be in the directory `~/repos/rocBLAS/build/library-package/lib`.

The include file `rocblas.h` will be in the directory `~/repos/rocBLAS/build/library-package/include`.

#### Running verification code
You can verify the installation by running the following commands:
```
cd ~/repos/rocBLAS/build/clients-build/samples-build
./example-sscal
```
#### Example code
For example code that calls rocBLAS please see the following blog on the right side
[Example C code calling rocBLAS routine](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Example-C-code-calling-rocBLAS-routine).

## Additional notes
#### Tensile
[Tensile](https://github.com/RadeonOpenCompute/Tensile) is tool for generating the
gemm kernels in rocBLAS. It is an integral part of rocBLAS, and Tensile kernels
will be automatically built and included in rocBLAS. The Tensile code is open source
and it is a part of [Radeon Open Compute](https://github.com/RadeonOpenCompute).

#### clang
[clang](http://clang.llvm.org/) is used to compile host CPU code for tests.
The correct version will be in /opt/rocm/hcc/bin. You can check that you
have the version of clang that is suitable for your version of ROCM as follows:

  * clang-3.8 should be used on and after ROCM 1.5.
  * clang-3.5 should be used on and before ROCM 1.4.

Get the ROCM version with `uname -a`. Get the clang version with `clang --version`.
If you have the incorrect version of clang installed on your machine, you
can install on Ubuntu with the following commands:
```
sudo apt-get update
sudo apt-get install clang-3.x (x is either 5 or 8)
```
Add symlinks with the following commands:
```
cd /usr/bin
sudo ln -s clang-3.x clang
sudo ln -s clang++-3.x clang++
```

#### CMake 2.8 or later
There are three [cmake](https://cmake.org/runningcmake/) tools:

1. **cmake** is entirely command line mode (suitable for scripting).

2. **ccmake** gives a terminal based text similar to the windows GUI
   (recommended when X windows is not available but users want to see a window).

3. **cmake-gui** is most intuitive (recommended when GUI is available).

**cmake** is used in the instructions. If you want to see a configuration window, replace
cmake with **ccmake** wherever it appears.

On Ubuntu you can install cmake, ccmake, and cmake-gui with the following commands:
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-gui
sudo apt-get install cmake-curses-gui
```
#### Python 2.7
By default both python2 and python3 are on Ubuntu. You can check the installation with `python -V`.
Python is used in Tensile, and Tensile is part of rocBLAS. To build rocBLAS the default version of Python 
must be Python 2.7, not Python 3. 

#### Operating Systems
rocBLAS runs on Linux only: Ubuntu or Fedora.

For Ubuntu 16.04 and above use ROCM 1.5 and above,

For Ubuntu 14.02 and above use ROCM 1.4 and below,

#### Choose platform
rocBLAS is written with [HiP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP)
so it can run with [AMD's ROCM](https://radeonopencompute.github.io/)  or NVIDIA's CUDA hardware.

For NVIDIA platforms, please see the blog on the right side:
[Setting up enviroment on NVIDIA platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Setting-up-enviroment-on-NVIDIA-platform).

#### Recommended environment variables
It is recommended that the following environment variables be set: HIP_PATH = /opt/rocm/hip, HCC_HOME = /opt/rocm/hcc, PATH = $PATH:/opt/rocm/bin, LD_LIBRARY_PATH = $LD_LIBRARY_PATH:opt/rocm/lib.

If you are using Bash shell you can do this be adding the following to ~/.bashrc, and then running `source ~/.bashrc`.
```
export HIP_PATH=/opt/rocm/hip
export HCC_HOME=/opt/rocm/hcc
export PATH=$PATH:/opt/rocm/bin

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:opt/rocm/lib
```

#### [ROCM compatible CPU and GPUs](https://radeonopencompute.github.io/hardware.html)
Initially, rocBLAS optimization target is Fiji GPU, but it also runs on Hawaii GPUs.  If users' GPU is Fiji, users do not need to do anything.  If Hawaii, as required by HIP, users need to define an environment variable "ROCM_TARGET=hawaii".

## Known issues
* **Issue:** "Tensile could not be found because dependency Python Interp could not be
  found".

   **Solution:** Due to a bug in Tensile, you may need cmake-gui 3.5 and above, though in the cmakefiles it requires 2.8.

* **Issue:** "The C compiler "/opt/rocm/bin/hipcc" is not able to compile a simple test
  program". or CMake error when “Check for working CXX compiler: /opt/rocm/bin/hipcc – broken”.

   **Solution:** Choose /opt/rocm/bin/hcc as your C compiler.

* **Issue:** cmake-gui 2.8 fails

   **Solution:** use cmake-gui 3.5 or ccmake

* **Issue:** HIP (/opt/rocm/hip) was built using hcc 1.0.17172-ac6fc20-ae1d3ca-a102334, but you
  are using /opt/rocm/hcc/hcc with version 1.0.17215-a2e894b-349ec4f-b684991 from hipcc.
  (version does not match) . Please rebuild HIP including cmake or update HCC_HOME variable.

   **Solution:** Download HIP from github and use hcc to [build from source](https://github.com/ROCm-Developer-Tools/HIP/blob/master/INSTALL.md) and then use the build HIP instead of /opt/rocm/hip one or singly overwrite the new build HIP to this location.

* **Issue:** There is a mismatch in the version of Tensile installed on your machine and the version
  used by rocBLAS. To find the version of Tensile installed on your machine use the command
  `tensile --version`. The version of Tensile used by rocBLAS is the value of Tensile_TAG in
  the file ~/repos/rocblas/cmake/external-Tensile.cmake.

  **Solution:** Remove /usr/local/cmake/TensileConfig.cmake; then install rocBLAS

* **Issue:** For Carrizo - HCC RUNTIME ERROR: Fail to find compatible kernel

  **Solution:** Add the following to the cmake command when configuring: -DCMAKE_CXX_FLAGS="--amdgpu-target=gfx801"

* **Issue:** For MI25 (Vega10 Server) - HCC RUNTIME ERROR: Fail to find compatible kernel

  **Solution:** export HCC_AMDGPU_TARGET=gfx900

* **Issue:** When configuring with -DCMAKE_INSTALL_PREFIX=/opt/rocm/rocblas  - problem creating directory: /opt/rocm/rocblas 
  **Solution:** use sudo for cmake command

* **