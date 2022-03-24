In the following we provide information on how to build TACoS on a Linux system (e.g., Fedora or Ubuntu). Note that for other unix-based systems the commands and required packages may vary.

## Dependencies

The following packages and libraries are needed in order to compile TACoS:
* a toolchain to build c++-code (Ubuntu: build-essential, Fedora: @development-tools)
* cmake (Ubuntu: cmake, Fedora: cmake)
* boost (Ubuntu: libboost-dev, Fedora: boost-devel)
* boost program options (Ubuntu: libboost-program-options-dev, Fedora: already included in boost-devel)
* protobuf (Ubunu: libprotobuf-dev, Fedora: protobuf-devel)
* graphviz (Ubuntu: libgraphviz-dev, Fedora: graphviz-devel)

The following dependencies are also needed, but will be fetched by cmake if not found on the system:
* pkg-config (Ubuntu: pkg-config, Fedora: pkgconfig)
* fmt (Ubuntu: libfmt-dev, Fedora: fmt-devel)
* spdlog (Ubuntu: libspdlog-dev, Fedora: spdlog-devel)
* range-v3 (Ubuntu: librange-v3-dev, Fedora: range-v3-devel)
* tinyxml2 (Ubuntu: tinyxml2-dev, Fedora: tinyxml2-devel)
* Catch2 (Fedora: catch-devel)


To install all dependencies on Ubuntu, run:

    sudo apt install build-essential cmake pkg-config libfmt-dev libspdlog-dev libboost-dev libprotobuf-dev librange-v3-dev graphviz libgraphviz-dev

To install all dependencies on Fedora, run:

    sudo dnf install @development-tools cmake pkg-config fmt-devel spdlog-devel boost-devel protobuf-devel range-v3-devel graphviz-devel

## Compiling

TACoS is a CMake-based project with a default out-of-source build. To compile the library, after cloning the repository, perform the following steps:

1. Run cmake to configure the project:

        cmake -B build

2. Build the project:

        cmake --build build # optionally add -j`nproc` to build with multiple parallel jobs

The resulting binaries and libaries will be in `./build`.