# External dependencies:
* Conan 0.9 or later (https://conan.io/downloads)
* CMake (3.0.2 or later)

# Building on Mac or Unix-like platforms
Create a "build" directory under the Sparrow trunk folder and go there ($sprDir/build). Then run the following commands

    conan install .. --build=missing
    cmake ..
    cmake --build .

Optionally, you can also install it:

    cmake --build . -- install
 

# Compiling Sparrow compiler on Windows 64-bit
* not tried since a long while

# Running the tests
Go into "test" folder of Sparrow distribution and run:

    ./test-all.pl

the tests should run successfully (at least the vast majority of them)

# Using docker
Get the `sparrowlang/sparrow` docker image. This contains a pre-compiled Sparrow installation inside it.
Try running:

    SparrowCompiler --help

Running

    ./test-all.pl

starts executing all the Sparrow tests.