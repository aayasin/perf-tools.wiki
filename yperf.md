`yperf` profiles, analyzes profiling data and advises for SW optimization of your workload in one-shot (a single profiling run).

It is an automated rather quick implementation of the [From Top-down Microarchitecture Analysis to Structured Performance Optimizations](https://github.com/user-attachments/files/17758437/Towards.Structured.Optimizations.Ahmad.Yasin.NANDA.2023.pptx) idea.

# Demo
![perf-tools yperf demo](https://github.com/user-attachments/assets/ae7ec87f-43e3-4211-8e6a-7ae8aa5c3ebb)

Command lines used in the demo:

    git clone --recurse-submodules https://github.com/aayasin/perf-tools
    cd /path/to/perf-tools
    make tramp3d-v4
    ./yperf record --clang++ -w -std=gnu++11 tramp3d-v4.cpp -o tramp3d-v4
    ./yperf report --clang++ -w -std=gnu++11 tramp3d-v4.cpp -o tramp3d-v4
    ./yperf advise