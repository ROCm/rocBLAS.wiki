```c
#include <stdlib.h>
#include <stdio.h>
#include <vector>
#include <math.h>
#include "rocblas.h"

using namespace std;

int main()
{
    rocblas_int N = 10240;
    float alpha = 10.0;

    vector<float> hx(N);
    vector<float> hz(N);
    float* dx;
    float tolerance = 0, error;

    rocblas_handle handle;
    rocblas_create_handle(&handle);

    // allocate memory on device
    hipMalloc(&dx, N * sizeof(float));

    // Initial Data on CPU,
    srand(1);
    for( int i = 0; i < N; ++i )
    {
        hx[i] = rand() % 10 + 1;  //generate a integer number between [1, 10]
    }

    // save a copy in hz 
    hz = hx;

    hipMemcpy(dx, hx.data(), sizeof(float) * N, hipMemcpyHostToDevice);

    rocblas_sscal(handle, N, &alpha, dx, 1);

    // copy output from device memory to host memory
    hipMemcpy(hx.data(), dx, sizeof(float) * N, hipMemcpyDeviceToHost);

    // verify rocblas_scal result
    for(rocblas_int i=0;i<N;i++)
    {
        error = fabs(hz[i] * alpha - hx[i]);
        if(error > tolerance)
        {
          printf("error in element %d: CPU=%f, GPU=%f ", i, hz[i] * alpha, hx[i]);
          break;
        }
    }

    if(error > tolerance)
    {
        printf("SCAL Failed !\n");
    }
    else
    {
        printf("SCAL Success !\n");
    }

    hipFree(dx);
    rocblas_destroy_handle(handle);
    return 0;
}
```
=================================
## Use hipcc Compiler:

The recommend host compiler is [hipcc] (https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/) (an alias of hcc). 
You may need to add /opt/rocm/bin to your path with the following:
```
export PATH=$PATH:/opt/rocm/bin
```

If the above code is pasted into a file rocblas_sscal_example.cpp the following makefile can be used to build an executable. You will need to give the location of the library with 
```
export LD_LIBRARY_PATH=~/repos/rocBLAS/build/library-package/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
```
Run the executable with the command 
```
./rocblas_sscal_example
```
```
# Makefile assumes rocBLAS is installed in $(HOME)/repos/rocBLAS/build/library-package
ROCBLAS_INSTALL_DIR=$(HOME)/repos/rocBLAS/build/library-package
ROCBLAS_INCLUDE=$(ROCBLAS_INSTALL_DIR)/include
ROCBLAS_LIB_PATH=$(ROCBLAS_INSTALL_DIR)/lib
ROCBLAS_LIB=rocblas-hcc
HIP_INCLUDE=/opt/rocm/hip/include
LDFLAGS=-lm -L$(ROCBLAS_LIB_PATH) -l$(ROCBLAS_LIB)
LD=hipcc
CFLAGS=-I$(ROCBLAS_INCLUDE) -I$(HIP_INCLUDE)
CPP=hipcc
OBJ=rocblas_sscal_example.o
EXE=rocblas_sscal_example

%.o: %.cpp
        $(CPP) -c -o $@ $< $(CFLAGS)

$(EXE) : $(OBJ)
        $(LD) $(LDFLAGS) $(OBJ) -o $@ 

clean:
        rm -f $(EXE) $(OBJ)
```  


=================================
## Use standard g++ Compiler:

Add ``` -D__HIP_PLATFORM_HCC__ -I/opt/rocm/include ``` into your compiler flag.
Tell g++  your ```librocblas.so``` PATH (Here, mine is in ```/opt/rocm/lib64```) 
and hip_hcc path (By default in ``` /opt/rocm/lib```)
Tell your rocblas.h header (mine in /opt/rocm/include)

The whole command is 

``` g++ rocblas_sscal_example.cpp  -D__HIP_PLATFORM_HCC__ -I/opt/rocm/include -L/opt/rocm/lib -lhip_hcc -L/opt/rocm/lib 64 -lrocblas ```

