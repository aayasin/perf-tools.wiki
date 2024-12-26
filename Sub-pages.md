# Instruction-mixes
Starting from lbr.py 1.04 version perf-tools supports getting i-mix stats for user-defined instructions by passing **LBR_IMIX** env variable to do.py run.  

For example, running:  
`$ LBR_IMIX='jz jnz and' ./do.py profile -pm 100 -a './CLTRAMP3D 12'`  
will dump all stats in a *info.log file, including the user-defined instructions.  

For example, the *info.log file from above will include the defined instructions in the Global stats section:  

```
Global stats:  
perf-tools' lbr.py module version 1.04  
LBR samples: {total_cycles: 563681, IPs: {}, bad: 0, bogus: 111, total: 3754, events: {r20c4:ppp: 3753}, size: {max: 1348, avg: 257.0, min: 114}}  

estimate of          non-cold code footprint [KB]:     919.06  
count of                   non-cold code 4K-pages:       1571  
proxy count of                     non-cold loops:        329   :(see hot loops below)  
count of      backward taken conditional branches:      15000   :   1.60% of ALL  
count of       forward taken conditional branches:      37745   :   4.02% of ALL  
count of                    ST-STACK instructions:      23071   :   2.46% of ALL  
count of                   CISC-TEST instructions:      32953   :   3.51% of ALL  
count of                        CALL instructions:      19779   :   2.11% of ALL  
count of                         RET instructions:      20047   :   2.14% of ALL  
count of                        PUSH instructions:      64742   :   6.90% of ALL  
count of                         POP instructions:      60693   :   6.47% of ALL  
count of                  VZEROUPPER instructions:        677   :   0.07% of ALL  
count of                          JZ instructions:      67621   :   7.21% of ALL  
count of                         JNZ instructions:      33799   :   3.60% of ALL  
count of                         AND instructions:      22232   :   2.37% of ALL  
count of                         LOAD insts-class:     164119   :  17.49% of ALL  
count of                        STORE insts-class:      58415   :   6.22% of ALL  
count of                         LOCK insts-class:         67   :   0.01% of ALL  
count of                     PREFETCH insts-class:          0   :   0.00% of ALL  
count of              VEC128-INT comp insts-class:       1287   :   0.14% of ALL  
count of              VEC256-INT comp insts-class:        300   :   0.03% of ALL  
count of              VEC512-INT comp insts-class:          0   :   0.00% of ALL  
count of                VECX-INT comp insts-class:         69   :   0.01% of ALL  
count of                         ALL instructions:     938470   : 100.00% of ALL  
count of      indirect (call/jump) of >2GB offset:          0  
count of     mispredicted indirect of >2GB offset:          0  
#Global-stats-end  
```

# JIT-profiling

Just-In-Time support is integrated to the master branch.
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

