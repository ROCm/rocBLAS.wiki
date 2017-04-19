* in base: "export HIP_TRACE_API=1" (reset by =0)
Launch your application, then it profiles every HIP APIs, including rocBLAS kernels.

* "export HIP_LAUNCH_BLOCKING = 0": make HIP APIs host-synchronous so they are blocked until any kernel launches or data-copy commands are complete (an alias is CUDA_LAUNCH_BLOCKING)

* For more profiling tools, see [Profiling and Debugging HIP Code](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/blob/master/docs/markdown/hip_profiling.md#profiling-hip-apis) 