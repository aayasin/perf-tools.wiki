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


# [Sub-pages](https://github.com/aayasin/perf-tools/wiki/Sub-pages)
[Instruction mixes](https://github.com/aayasin/perf-tools/wiki/Sub-pages#Instruction-mixes)

[Windows support](https://github.com/aayasin/perf-tools/wiki/Windows-support)

# Useful tools
## profilers
[Intel PCM](https://github.com/intel/pcm)

[perf](https://www.brendangregg.com/perf.html)

[scalene](https://github.com/plasma-umass/scalene), [coz](https://github.com/plasma-umass/coz)

[VTune](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide)
## workloads
[stress-ng](https://wiki.ubuntu.com/Kernel/Reference/stress-ng)
### Clickhouse (database)
Quick [install](https://clickhouse.com/docs/en/install#quick-install) with [Ontime](https://clickhouse.com/docs/en/getting-started/example-datasets/ontime) dataset.

Start server on 8-cores: `cd /path/to/ClickHouse/data && numactl -C 4-11 ./clickhouse server -C lz4_config.xml &`

Start clients: `cd /path/to/ClickHouse/data && numactl -C 64-80 clients.sh`
where `clients.sh` spawns 16-processes where each execute the following query say 10 times.

`./clickhouse client --port=9000  --multiquery "SELECT avg(c1) FROM ( SELECT Year, Month, count(*) AS c1 FROM ontime GROUP BY Year, Month );SELECT DayOfWeek, count(*) AS c FROM ontime WHERE Year>=2000 AND Year<=2008 GROUP BY DayOfWeek ORDER BY c DESC;SELECT DayOfWeek, count(*) AS c FROM ontime WHERE DepDelay>10 AND Year>=2000 AND Year<=2008 GROUP BY DayOfWeek ORDER BY c DESC;SELECT Origin, count(*) AS c FROM ontime WHERE DepDelay>10 AND Year>=2000 AND Year<=2008 GROUP BY Origin ORDER BY c DESC LIMIT 10;SELECT IATA_CODE_Reporting_Airline AS Carrier, count(*) FROM ontime WHERE DepDelay>10 AND Year=2007 GROUP BY Carrier ORDER BY count(*) DESC;SELECT IATA_CODE_Reporting_Airline AS Carrier, avg(DepDelay>10)*100 AS c3 FROM ontime WHERE Year=2007 GROUP BY Carrier ORDER BY c3 DESC;SELECT IATA_CODE_Reporting_Airline AS Carrier, avg(DepDelay>10)*100 AS c3 FROM ontime WHERE Year>=2000 AND Year<=2008 GROUP BY Carrier ORDER BY c3 DESC;SELECT Year, avg(DepDelay>10)*100 FROM ontime GROUP BY Year ORDER BY Year;SELECT DestCityName, uniqExact(OriginCityName) AS u FROM ontime WHERE Year >= 2000 and Year <= 2010 GROUP BY DestCityName ORDER BY u DESC LIMIT 10;SELECT Year, count(*) AS c1 FROM ontime GROUP BY Year;SELECT min(Year), max(Year), IATA_CODE_Reporting_Airline AS Carrier, count(*) AS cnt, sum(ArrDelayMinutes>30) AS flights_delayed, round(sum(ArrDelayMinutes>30)/count(*),2) AS rate FROM ontime WHERE DayOfWeek NOT IN (6,7) AND OriginState NOT IN ('AK', 'HI', 'PR', 'VI') AND DestState NOT IN ('AK', 'HI', 'PR', 'VI') AND FlightDate < '2010-01-01' GROUP by Carrier HAVING cnt>100000 and max(Year)>1990 ORDER by rate DESC LIMIT 1000;"`

Performance is measured by average execution time of above query.

Stop server: `killall clickhouse`

## resources
[Multicore Performance Scalability via VTune (whitepaper)](https://www.qtsoftware.de/vertrieb/case/Measure%20Application%20Performance%20Scalability_v3.pdf)

[Performance Analysis and Tuning on Modern CPUs (book by Denis Bakhvalov)](https://github.com/dendibakh/perf-book/releases/tag/2.0_release)

# Related pages
[Yasin's publications](https://sites.google.com/site/analysismethods/yasin-pubs)

[github.com/intel/perfmon](https://github.com/intel/perfmon/tree/main)

[Pyramid of Platform Analysis and Optimizations](https://www.linkedin.com/posts/activity-6979890579073560576-IGsS/)
