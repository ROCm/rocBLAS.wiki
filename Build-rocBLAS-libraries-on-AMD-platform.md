## Operating Systems

Linux only: Ubuntu or Fedora.
 
If ROCM 1.5 and above, Ubuntu 16.04 and above 

If ROCM 1.4 and below, Ubuntu 14.02 and above 

## Choose platform

rocBLAS is written with [HiP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP) so it
 can run with [AMD's ROCM](https://radeonopencompute.github.io/)  or NVIDIA's CUDA hardware.

For AMD platform and Ubuntu, ROCM can be installed with `sudo apt-get install rocm`. For other platforms, see [install ROCM](https://radeonopencompute.github.io/install.html). To verify the installation see [install ROCM](https://radeonopencompute.github.io/install.html)

For NVIDIA platforms, please see the blog on the right side: [Setting up enviroment on NVIDIA platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Setting-up-enviroment-on-NVIDIA-platform). 

## Dependencies

#### clang-3.5 (on and before ROCM 1.4) or clang-3.8 (on and after ROCM 1.5)
Check the ROCM version with
```
uname -a
```
[clang](http://clang.llvm.org/) is used to compile host CPU code for tests. By default, clang-3.5 is installed on Ubuntu. If not, you can install it with 
```
sudo apt-get update
sudo apt-get install clang-3.x (x is either 5 or 8)
```
Add symlinks with the following: 
```
cd /usr/bin
sudo ln -s clang-3.x clang 
sudo ln -s clang++-3.x clang++
```  

#### CMake 2.8 or later

On Ubuntu you can install [cmake](https://cmake.org/runningcmake/). There are three types of tools: 
**cmake-gui, ccmake and cmake.**

**cmake-gui** is most intuitive (recommended when GUI is available). 

**ccmake** gives a terminal based text similar to the windows GUI (recommended when X windows is not available but users want to see a window). 

**cmake** is entirely command line mode (suitable for scripting). 

In the following, we use **cmake** as the example. If you want to see a configuration window, replace cmake with **ccmake** wherever it appears.    
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-gui
sudo apt-get install cmake-curses-gui
```
#### Python 2.7 or later
By default both python2 and python3 are on Ubuntu. You can check the installation with `python -V`
#### PyYAML
On Ubuntu you can install PyYAML with 
```
sudo apt-get install python-yaml
```

## Download

Clone rocBLAS with the following. Here it is assumed you will clone rocBLAS into the directory ~/repos/rocBLAS. You can choose to clone into any directory of your choice. 
```
cd ~; mkdir -p repos; cd repos
git clone -b master https://github.com/RadeonOpenCompute/rocBLAS.git
```

## Configure
Configure using ccmake with the following:
```
mkdir ~/repos/rocBLAS-build
cd ~/repos/rocBLAS-build

cmake ../rocBLAS -DBUILD_LIBRARY=ON -DBUILD_WITH_TENSILE=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-fPIC
```

## Build
Build with
```
cd ~/repos/rocBLAS-build
make -j`nproc` VERBOSE=1 2>&1 | tee make.lib.out
```
## Libraries and include files

After a successful build, libraries `librocblas-hcc.a` and `libTensile.a` will be in the directory `rocBLAS-build/library-package/lib`. To call rocBLAS routines you need to link to both libraries.

The include file `rocblas.h` will be in the directory `rocBLAS-build/library-package/include`.

## Example code
For example code that calls rocBLAS please see the following blog on the right side [Example C code calling rocBLAS routine](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Example-C-code-calling-rocBLAS-routine).

## Additional notes

#### Tensile
[Tensile](https://github.com/RadeonOpenCompute/Tensile) is tool for generating the gemm kernels in rocBLAS. It is an integral part of rocBLAS, and Tensile kernels will be automatically built and included in rocBLAS. The Tensile code is open source and it is a part of 
[Radeon Open Compute](https://github.com/RadeonOpenCompute).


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
* Issue: "Tensile could not be found because dependency Python Interp could not be
  found".

  Solution: Due to a bug in Tensile, you may need cmake-gui 3.5 and above, though in the cmakefiles it requires 2.8.

* Issue: "The C compiler "/opt/rocm/bin/hipcc" is not able to compile a simple test
  program". or CMake error when “Check for working CXX compiler: /opt/rocm/bin/hipcc – broken”.

Solution: Choose /opt/rocm/bin/hcc as your C compiler. 

* Issue: As shown in [Issue #64](https://github.com/RadeonOpenCompute/rocBLAS/issues/64)

Solution: The bug is introduced in ROCM 1.4. You need to change the HIP source file manually, which is  
in  "/opt/rocm/hip/include/hip/hcc_detail/hip_vector_types.h" where
the definition of float2 and other vector types are commented out by "#if 0" in line 35.
Please change "0" to "`__HCC__`". Hope this bug can be fixed in ROCM 1.5

* Issue: cmake-gui 2.8 fails

Solution: use cmake-gui 3.5 or ccmake

* Issue: Check "BUILD_WITH_TENSILE" and build. Later, uncheck it and configure and regenerate on Cmake-gui or ccamke. But tensile still builds. 

Solution: There is bug in CMake Cache. Even you seem to regenerate cmakefile, the cached does not change accordingly. Please go to "library-build/CMakecache.txt" and  change line 21 "BUILD_WITH_TENSILE:UNITIALIZED=ON" to "=OFF".

* Issue: HIP (/opt/rocm/hip) was built using hcc 1.0.17172-ac6fc20-ae1d3ca-a102334, but you are using /opt/rocm/hcc/hcc with version 1.0.17215-a2e894b-349ec4f-b684991 from hipcc. (version does not match) . Please rebuild HIP including cmake or update HCC_HOME variable. 

Solution: Download HIP from github and use hcc to [build from source](https://github.com/ROCm-Developer-Tools/HIP/blob/master/INSTALL.md) and then use the build HIP instead of /opt/rocm/hip one or singly overwrite the new build HIP to this location. 
