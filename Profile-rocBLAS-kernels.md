### By environment variable 
* In bash: "export HIP_TRACE_API=1" (reset by =0)
Launch your application, then it profiles every HIP APIs, including rocBLAS kernels.

* "export HIP_LAUNCH_BLOCKING = 0": make HIP APIs host-synchronous so they are blocked until any kernel launches or data-copy commands are complete (an alias is CUDA_LAUNCH_BLOCKING)

* For more profiling tools, see [Profiling and Debugging HIP Code](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/blob/master/docs/markdown/hip_profiling.md#profiling-hip-apis) 

The IR and ISA can be dumped by setting the following environment variable before building and running the app.
 
`export KMDUMPISA=1`

`export KMDUMPLLVM=1`

`export KMDUMPDIR=/path/to/dump`

### By roprof

a tool very similar to nvprof, roprof is a command line tool to profile HIP kernels, roprof is located in `/opt/rocm/profiler/bin`

example usage

`/opt/rocm/profiler/bin/rcprof -T -a profile.atp ./your_executable`

it will dump several a bunch of profile.HSA*.html files, you can view it by any internet browser. 

`/opt/rocm/profiler/bin/rcprof` --help for more options







