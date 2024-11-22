# Demo
![perf-tools yperf demo](https://github.com/user-attachments/assets/ae7ec87f-43e3-4211-8e6a-7ae8aa5c3ebb)

## Command lines

    cd /path/to/perf-tools
    make tramp3d-v4
    ./yperfrecord --clang++ -w -std=gnu++11 tramp3d-v4.cpp -o tramp3d-v4
    ./yperfreport --clang++ -w -std=gnu++11 tramp3d-v4.cpp -o tramp3d-v4
    ./yperfadvise