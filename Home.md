Welcome to the perf-tools wiki!
* Vision 

![Structured SW Tuning flow - Ahmad Yasin, May 2022](https://github.com/user-attachments/assets/d839bf2b-a8be-466d-944d-6ab189dc62f7)

# Trainings

* [From Top-down Microarchitecture Analysis to Structured Performance Optimizations](https://github.com/user-attachments/files/17758437/Towards.Structured.Optimizations.Ahmad.Yasin.NANDA.2023.pptx). Ahmad Yasin, NANDA Workshop, Sep. 2023, DOI: 10.52843. [recording](https://doi.org/10.52843/cassyni.gtjvgt)
* [Towards Structured SW Tuning - Ahmad Yasin, May 2022](https://github.com/user-attachments/files/17758391/Towards.Structured.SW.Tuning.-.Ahmad.Yasin.May.2022.pptx)

# JIT profiling
Just-In-Time support is experimental through the [`JIT-profiling`](https://github.com/aayasin/perf-tools/tree/JIT-profiling) branch.
* So far it is tested with Java (OpenJDK and Hotspot) and oneDNN.
* JIT profiling is supported only in system-wide mode.

Follow the tips that do.py prints to screen on first run, e.g. a recent-enough perf tool is needed.

## Steps to profile a JIT workload
1. [Java-only] get flags to include in your Java launcher
`./do.py profile --tune :perf-jit:1 -s1 -pm 4`

This should quickly return while printing something like:

    INFO: system-wide profiling.
    INFO: JIT profiling: if Java; make sure JVM was started with '-XX:+PreserveFramePointer -agentpath:/usr/lib/linux-tools/5.19.0-40-generic/libperf-jvmti.so'.

2. Start your workload when passing flags from step 1 to your JVM. Once it is in steady-state;
3. Collect profiles using:
`do.py profile -s10 -o my-workload --tune :perf-jit:1 :help:0 --perf /path/to/recent/perf --mode profile`

This step will collect multiple profiles, each is 10-seconds long.
Make sure your workload is still running once do.py returns.

4. Process using:
`do.py profile -s10 -o my-workload --tune :perf-jit:1 :help:0 --perf /path/to/recent/perf --mode process`


# Sub-pages
[Instruction mixes](https://github.com/aayasin/perf-tools/wiki/Getting-i%E2%80%90mix)

[Windows support](https://github.com/aayasin/perf-tools/wiki/Windows-support)

# Useful tools
## profilers
[Intel PCM](https://github.com/intel/pcm)

[perf](https://www.brendangregg.com/perf.html)

[scalene](https://github.com/plasma-umass/scalene), [coz](https://github.com/plasma-umass/coz)

[VTune](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide)
## workloads
[stress-ng](https://wiki.ubuntu.com/Kernel/Reference/stress-ng)

## resources
[Multicore Performance Scalability via VTune (whitepaper)](https://www.qtsoftware.de/vertrieb/case/Measure%20Application%20Performance%20Scalability_v3.pdf)

[Performance Analysis and Tuning on Modern CPUs (book by Denis Bakhvalov)](https://github.com/dendibakh/perf-book/releases/tag/2.0_release)

# Related pages
[Yasin's publications](https://sites.google.com/site/analysismethods/yasin-pubs)

[github.com/intel/perfmon](https://github.com/intel/perfmon/tree/main)

[Pyramid of Platform Analysis and Optimizations](https://www.linkedin.com/posts/activity-6979890579073560576-IGsS/)
