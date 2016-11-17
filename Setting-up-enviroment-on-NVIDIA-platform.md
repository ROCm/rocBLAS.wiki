### Install [CUDA] (https://developer.nvidia.com/cuda-downloads) 


### Add the ROCm apt repository

For Debian based systems, like Ubuntu, configure the Debian ROCm repository as follows:

`wget -qO - http://packages.amd.com/rocm/apt/debian/rocm.gpg.key | sudo apt-key add -`

`sudo sh -c 'echo deb [arch=amd64] http://packages.amd.com/rocm/apt/debian/ xenial main > /etc/apt/sources.list.d/rocm.list'`

### Update and install

Next, update the apt-get repository list and install/update the hip_nvcc package:

`sudo apt-get update`

`sudo apt-get install hip_nvcc`  

 Notice: DO NOT `sudo apt-get install rocm`


### Verify your installation
`cd /opt/rocm/hip/bin`

`./hipconfig`

It will shows

`== hipconfig`
`HIP_PATH     : /opt/rocm/hip/bin`
`HIP_PLATFORM : nvcc`
`CPP_CONFIG   :  -D__HIP_PLATFORM_NVCC__=  -I/opt/rocm/hip/bin/include -I/usr/local/cuda/include`

add `/opt/rocm/hip/bin` in your environment variable


### Choose platform
choose platform as NVIDIA on cmake-gui or ccmake. The following steps will be the same as described in blog "Build rocBLAS library on AMD platform"


