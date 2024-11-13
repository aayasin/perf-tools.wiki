# Software Code Prefetch

SW prefetch instructions for code — `PREFETCHIT1` and `PREFETCHIT0` — can improve the performance of large code footprint workloads by prefetching code into the core ahead of time.

The support is for RIP-relative memory address and in 64-bit mode only. RIP-relative lets the processor fetch the specified code line address early during the fetch pipeline. This choice avoids the need for software to hoist prefetch too far ahead of the miss site; hence, fewer paths leading to the miss site need to be covered.

Compared to PFEFETCHT2, the new instructions do not pollute the data TLBs with instruction lines and fetch the line in a Shared coherency state.

## Prefetch Insertions
* Prefetch i-cache (IC) misses that are the target of BTB-miss (also known as Unknown Branch).
  * Hard icache-misses are targets of jumps.
  * BPU run-ahead can fetch IC-miss in the shadow of known branches (no BAClear).
  * Thus, the most critical IC-misses: jump (BTB-miss) -> target (IC-miss).
* Use large pages.
  * Let the prefetch hit in iTLB.
* Other guidelines.
  * Valid address[5:0] bits.
  * Support a single prefetch per 32B line unless two prefetches are spaced by eight instructions.
  * Lines to be prefetched are fully packed (no 0000H).
  * Do *not* use `0F 18 /4-7H` as a NOP. Intel’s SDM recommends `0F 1F 80 00 00 00 00H` for a 7-byte NOP.

## Profiling for Code Prefetch
The following PMU capabilities may be used to identify prefetch candidates and facilitate prefetch insertion for the aforementioned PREFETCHIT1 instruction.

PMU Events

    FRONTEND_RETIRED.L2_MISS
    FRONTEND_RETIRED.UNKNOWN_BRANCH
    FRONTEND_RETIRED.LATENCY_GE_64/128
    FRONTEND_RETIRED.LATE_SWPF

* Timed PEBS: New Retire Latency field for all precise samples. 

Refer to https://perfmon-events.intel.com/ for programming details of performance monitoring events.
