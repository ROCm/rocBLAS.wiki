## Train Tensile for rocBLAS

Below are 10 steps that can be used to build Tensile and rocBLAS for the sizes specified in rocblas_sgemm_asm_miopen.yaml


1.  `git clone -b develop  https://github.com/ROCmSoftwarePlatform/Tensile.git`
2.  `cd Tensile`
3.  `mkdir build`
4.  `cd build`
5.  `time python ../Tensile/Tensile.py ../Tensile/Configs/rocblas_sgemm_asm_miopen.yaml ./ 2>&1 | tee Tensile.out`
6.  `cd ../..`
7.  `git clone -b develop https://github.com/ROCmSoftwarePlatform/rocBLAS.git`
8.  `cd rocBLAS`
9.  `cp  ../Tensile/build/3_LibraryLogic/*.yaml   library/src/blas3/Tensile/Logic/asm_miopen`
10. `./install.sh -idc -l asm_miopen`

#### Notes on each step
1.  Clones the develop branch of Tensile
2.  Change to Tensile directory
3.  Make a directory for building Tensile
4.  Change to build directory
5.  Time the build of Tensile, and echo output to Tensile.out. This builds Tensile for the kernel parameters and sizes specified in rocblas_sgemm_asm_miopen.yaml. The output are the .yaml files in 3_LibraryLogic. These output files contain all the information rocBLAS needs to build the assembly files for sgemm. 
6.  Change directory
7.  Clone the develop branch of rocBLAS
8.  Change directory
9.  Copy the .yaml files for rocblas_sgemm_asm_miopen.yaml from Tensile to rocBLAS. These files contain the information to build the sgemm assembly kernels in rocBLAS
10. Build and install rocBLAS using the specifications in the .yaml files in  library/src/blas3/Tensile/Logic/asm_miopen. The `install.sh` flag `d` installs dependencies. You only need this the first time you run install.sh. For subsequent runs use `./install.sh -ic -l asm_miopen`.


