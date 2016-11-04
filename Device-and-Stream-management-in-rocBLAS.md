
## HIP Device management

hipSetDevice() & hipGetDevice() are HIP device management APIs. They are NOT part of BLAS library routines.

Before any HIP kernel invocation (including rocBLAS), users always need to call the hipSetDevice() to set a device,e.g. device 1. If users do not explicitly call it, the system by default set it as device 0. Until users explicitly call another hipSetDevice() to reset to another device, their following HIP kernels are always launched on device 1.

The above is a HIP (also CUDA) device management approach and has nothing to do with rocBLAS.
rocBLAS honors the above and assume users have already set the device before any rocBLAS routine call.

Once users set the device, they create a handle by

      `rocblas_status rocblas_create_handle(rocblas_handle *handle)`

The subsequent rocBLAS routines take this handle. rocBLAS ONLY query (by hipGetDevice) the user's device 
rocBLAS but does NOT set a device for users. If rocBLAS does not see a valid device, it will return error message to users. It is users' responsibility to provide a valid device to rocBLAS, and ensure the device safety as explained soon.

Users CANNOT switch devices between rocblas_create_handle() and rocblas_destroy_handle() like the cuBLAS requires.

If users want to change device, they must destroy the current handle, and create another rocBLAS handle (context). 

## Stream management
HIP kernels are always launched in a stream (or called queue, they are the same thing). 

If users do not explicitly specify a stream, the system by default provides a 0 stream. This default stream is maintained by system. Users cannot create or destroy the default stream.

HIP kernels are invoked in rocBLAS routines. rocBLAS handle is always associated with a stream. 
rocBLAS handle pass its stream to the kernels in the rocBLAS routine.

If users do not do anything, rocBLAS has already taken the default 0 stream for them. However, users can freely create a new stream (with hipStreamCreate) and bind it to the rocBLAS handle. 
        
      `rocblas_set_stream(rocblas_handle handle, hipStream_t stream_id)`

Users can switch streams freely for a rocBLAS handle. One rocBLAS routine only takes one stream in one invocation.   

Also notice if users create a stream, they must destroy it finally. 

## Multiple stream and multiple device management
I use an example to illustrate it. 
Say, if the system has 4 HIP devices, users can run 4 rocBLAS handles (or called contexts) on 4 devices at the same time.
but can NOT run a single rocBLAS handle at 4 devices.
User can also run 4 multiple streams on the 4 devices.



