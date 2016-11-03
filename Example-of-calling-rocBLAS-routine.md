`#include <stdlib.h>`

`#include <stdio.h>`

`#include <vector>`

`#include "rocblas.h"`

`#include "utility.h"` 

`using namespace std;`

`int main() {`

    rocblas_int N = 10240;
    float alpha = 10.0;

    vector<float> hx(N);
    vector<float> hz(N);
    float *dx;

    rocblas_handle handle;
    rocblas_create_handle(&handle);

    //allocate memory on device
    hipMalloc(&dx, N * sizeof(float));

    //Initial Data on CPU, rocblas_init is declared in utility.h 
    srand(1);
    rocblas_init<float>(hx, 1, N, 1);

    //save a copy in hz
    hz = hx;

    hipMemcpy(dx, hx.data(), sizeof(float)*N, hipMemcpyHostToDevice);

    rocblas_sscal(handle, N, &alpha, dx, 1);

    //copy output from device memory to host memory
    hipMemcpy(hx.data(), dx, sizeof(float)*N, hipMemcpyDeviceToHost);

    //verify rocblas_scal result
    for(rocblas_int i=0;i<N;i++){
        if(hz[i] * alpha != hx[i]){
            printf("error in element %d: CPU=%f, GPU=%f ", i, hz[i]*alpha, hx[i]);
            break;
        }
    }

    hipFree(dx);
    rocblas_destroy_handle(handle);
    return 0;
`}`