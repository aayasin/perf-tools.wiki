# Bottlenecks View
[Quackle debug (a case for toplev --drilldown)](https://github.com/andikleen/pmu-tools/issues/273)

# Demos
## DSB

    git clone --recurse-submodules https://github.com/aayasin/perf-tools
    cd perf-tools
    make
    ./do.py setup-all --tune :xed:1
    sudo apt install clang
    ./do.py profile -a ./CLTRAMP3D -v1 --tune :sample:3 -pm 200