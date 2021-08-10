In the following we provide information on how to build TACoS on a Linux system (e.g., Fedora or Ubuntu). Note that for other unix-based systems the commands and required packages may vary.

## Dependencies

The following packages and libraries are needed in order to compile TACoS
* cmake (Ubuntu: cmake, Fedora: cmake)
* pkg-config (Ubuntu: ?, Fedora: pkgconfig)
* fmt (Ubuntu: libformat-dev, Fedora: fmt-devel)
* spdlog (Ubuntu: ?, Fedora: spdlog-devel)
* boost (Ubuntu: ?, Fedora: boost-devel)
* protobuf (Ubuntu: ?, Fedora: protobuf-devel)
* range-v3 (Ubuntu: ?, Fedora: range-v3-devel)
* graphviz (Ubuntu: ?, Fedora: graphviz-devel)

To install all dependencies on Ubuntu, run:

    ?

To install all dependencies on Fedora, run:

    $ sudo dnf install cmake pkg-config fmt-devel spdlog-devel boost-devel protobuf-devel range-v3-devel graphviz-devel

## Compiling

TACoS is a CMake-based project with a default out-of-source build. To compile the library, after cloning the repository, perform the following steps:

    $ cmake -B build
    $ cmake --build build # optionally add -j`nproc` to build with multiple parallel jobs

This will run cmake and then build all default targets. The resulting binaries and libaries will be in `./build`.