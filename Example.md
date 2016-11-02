`#include <stdlib.h>`

`#include <stdio.h>`

`#include <vector>`

`#include "rocblas.h"`

`#include "utility.h"` 

`using namespace std;`

`int main() {`

    rocblas_int N = 10240;
    rocblas_status status = rocblas_status_success;
    float alpha = 10.0;

    //Naming: dX is in GPU (device) memory. hK is in CPU (host) memory, plz follow this practice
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

    //copy vector is easy in STL; save a copy in hz which will be output of CPU BLAS
    hz = hx;

    hipMemcpy(dx, hx.data(), sizeof(float)*N, hipMemcpyHostToDevice);

    printf("N        rocblas(us)     \n");


    /* =====================================================================
         ROCBLAS  C interface
    =================================================================== */

    status = rocblas_sscal(handle,
                    N,
                    &alpha,
                    dx, 1);
    if (status != rocblas_status_success) {
        return status;
    }



    //copy output from device to CPU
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
    return rocblas_status_success;
}`