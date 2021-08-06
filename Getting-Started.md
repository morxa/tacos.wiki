In the following we provide information on how to build TACoS on a Linux system (e.g., Fedora or Ubuntu). Note that for other unix-based systems the commands and required packages may vary.

## Dependencies

The following packages and libraries are needed in order to compile TACoS
* libformat-dev

## Compiling

TACoS is a CMake-based project with a default out-of-source build. To compile the library, after cloning the repository, perform the following steps (assuming you have cloned the repository into the folder "tacos"):

`tacos$ mkdir build && cd build`

to create a build folder and cd into it.

`tacos/build$ cmake ..`

to invoke cmake to configure the project and create a Makefile.

`tacos/build$ make <target>`

to build the library (replace <target> by a desired CMake-target, leave empty to build the library and tests).