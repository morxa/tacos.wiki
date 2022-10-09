In the following we provide information on how to build TACoS on a Linux system (e.g., Fedora or Ubuntu). Note that for other unix-based systems the commands and required packages may vary.

## Dependencies

The following packages and libraries are needed in order to compile TACoS:

| Tool | Ubuntu Package | Fedora Package |
|------|----------------|----------------|
|  development tool chain | build-essential | @development-tools |
| compiler | build-essential | gcc-c++ |
| cmake | cmake | cmake |
| boost | libboost-dev | boost-devel |
| boost program options | libboost-program-options-dev | boost-devel |
| protobuf | libprotobuf-dev | protobuf-devel |
| graphviz |  | graphviz-devel |
| pkg-config | pkg-config | pkgconfig |
| fmt | libfmt-dev | fmt-devel |
| spdlog | libspdlog-dev | spdlog-devel |
| range-v3 | librange-v3-dev | range-v3-devel |
| tinyxml2 | tinyxml2-dev | tinyxml2-devel |


### Ubuntu
To install all dependencies on Ubuntu, run:

    sudo apt install build-essential cmake pkg-config  libboost-dev libboost-program-options-dev libprotobuf-dev graphviz libgraphviz-dev libfmt-dev libspdlog-dev librange-v3-dev libtinyxml2-dev git doxygen

To install all dependencies on Fedora, run:

    sudo dnf install @development-tools gcc-c++ cmake pkgconfig boost-devel protobuf-compiler protobuf-devel graphviz-devel fmt-devel spdlog-devel range-v3-devel tinyxml2-devel git doxygen

## Compiling

TACoS is a CMake-based project with a default out-of-source build. To compile the library, after cloning the repository, perform the following steps:

1. Run cmake to configure the project:

        cmake -B build

2. Build the project:

        cmake --build build # optionally add -j`nproc` to build with multiple parallel jobs

The resulting binaries and libaries will be in `./build`.