Right now, rocBLAS run on a single GPU at a time.

================
## HIP Device management

HipGet(Set)Device() is a already counter a HIP device management API. This is not a BLAS library routine.

Before any HIP kernel invocation (including rocBLAS), users always first call the hipSetDevice() to set a device,e.g. device 1 (if not explicitly, it is device 0 by the system). Until you explicitly call another hipSetDevice() to reset to another device, you always call HIP kernels on device 1.

The above is a HIP (also CUDA) device management approach and has nothing to do with rocBLAS.
rocBLAS honors the above and assume users have already set the device before any rocBLAS routine call.

======================

Once user set the device, users create a handle by

      "rocblas_status rocblas_create_handle(rocblas_handle *handle)"

The subsequent rocBLAS routines take this handle. Notice in this routine, rocBLAS ONLY hipGetDevice the user's device 
rocBLAS does NOT set a device for users. If rocBLAS does not see a valid device, it will return error message to users. But it is users responsibility to serve a valid device to rocBLAS. and ensure the device safety as explained soon.

But you can NOT switch devices between rocblas_create_handle() and rocblas_destroy_handle() like the cuBLAS does
If you want to, you have to destroy the current one, and create another rocBLAS handle (context). 

## Stream management

rocBLAS handle is always associated with a stream (or called queue, they are the same thing). 
If users do not explicitly specify a stream, the system by default provides a NULL or 0 stream. This is default stream is maintained by system. Users do not create or destroy the default stream.

However, users can freely create a new stream (by hipStreamCreate) and bind it to the rocBLAS handle 
        
      "rocblas_set_stream(rocblas_handle handle, hipStream_t stream_id)"

Users can switch streams freely for a rocBLAS handle 

## Multiple stream and multiple device management
If the system has 4 HIP devices, users can run 4 rocBLAS handles (or contexts) at 4 devices at the same time.
but can NOT run a single rocblas handle at 4 devices.

User can run 4 multiple streams on the 4 devices.



