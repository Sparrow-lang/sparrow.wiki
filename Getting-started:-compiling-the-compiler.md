# External dependencies:
* LLVM 3.5
* Boost 1.55.0
* CMake (3.0.2)
* Flex & Bison

# Building on Mac or Unix-like platforms
* use the default package manager to install the external dependencies
* Create a "build" directory under the Sparrow trunk folder ($sprDir/build)
* Open Cmake-GUI
* Set the source code dir to $sprDir
* Set the build dir to $sprDir\build
* Press "Configure" and then "Generate"
* If some errors appear, fix the errors are retry
* Build the solution
 

# Compiling Sparrow compiler on Windows 64-bit

### Prerequisites:
* Cmake (3.0.2)
* Python 2.7.8
* Microsoft Visual Studio 2013 (community edition)
* Boost 1.55.0 (download "boost_1_55_0-msvc-12.0-64.exe" from http://sourceforge.net/projects/boost/files/boost-binaries/1.55.0/)
* Flex & Bison for Windows
  * Download the installer from http://sourceforge.net/projects/winflexbison/
  * WARNING: pick version "win_flex_bison-2.5.4" and not the latest
    * This has the Bison 3.0 that we require

### Compile LLVM 3.5.0
* Get the source "Clang source code" - http://llvm.org/releases/download.html#3.5
* Unpack the archive - we use the $llvmDir to denote the location of this folder (e.g., c:\Libraries\llvm-3.5.0.src\)
* Create a "build" directory inside the source ($llvmDir/build)
* Open Cmake-GUI
* Set the source code dir to $llvmDir
* Set the build dir to $llvmDir\build
* Press "Configure"
  * When prompted about the generator for the project, select "Visual Studio 12 2013 Win64"
  * Select "Use default native compilers"
  * Configuration should be successful
  * Optional you can disable some features
    * Uncheck the following settings
      * LLBM_INCLUDE_DOCS
      * LLVM_INCLUDE_EXAMPLES
      * LLVM_INCLUDE_TESTS
      * LLVM_INCLUDE_UTILS
  * Press "Configure" again
* Press "Generate"
* Open LLVM.sln with Visual Studio (file is generated in the build directory)
* Select Release (or RelWithDebInfo) configuration
* Build the solution (this may take a long time) -- build it both in Release and Debug

### Compile the Sparrow compiler
* Create a "build" directory under the Sparrow trunk folder ($sprDir/build)
* Open Cmake-GUI
* Set the source code dir to $sprDir
* Set the build dir to $sprDir\build
* Press "Configure"
  * When prompted about the generator for the project, select "Visual Studio 12 2013 Win64"
  * Select "Use default native compilers"
  * Configuration should yield some errors
* Set BOOST_LIBRARYDIR to the directory with Boost libraries (e.g., C:/Libraries/boost_1_55_0/lib64-msvc-12.0)
* Set Boost_INCLUDE_DIR to the boost instalation dir (e.g., c:\Libraries\boost_1_55_0\)
* Set LLVM_DIR (e.g., C:/Libraries/llvm-3.5.0.src/build/share/llvm/cmake)
* Set BISON_EXECUTABLE to the win_bison.exe previously downloaded (e.g., C:/Libraries/win_flex_bison-2.5.4/win_bison.exe)
* Set FLEX_EXECUTABLE to the win_bison.exe previously downloaded (e.g., C:/Libraries/win_flex_bison-2.5.4/win_flex.exe)
* Set FLEX_INCLUDE_DIR to the win-flex-bison directory (e.g., C:/Libraries/win_flex_bison-2.5.4/)
* Press "Configure" again - everything should be ok now
* Press "Generate"
* Open SparrowCompiler.sln with Visual Studio (file is generated in the build directory)
* Build the solution

# Running the tests
- go into "test" folder
- run "test-all.pl" script
- the tests should run successfully