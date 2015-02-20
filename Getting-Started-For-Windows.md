To use a Windows PC to understand or extend LLILC, follow the steps below.
Note that all commands are typed from a Windows Command prompt.


* Install Git
  * Follow the instructions at [git-scm downloads](http://git-scm.com/downloads).
    Accept all its defaults



* Clone Modified LLVM to your PC
  * CD to where you want to place your clone.  Eg: cd \dotnet
  * Type: git clone https://github.com/microsoft/llvm -b MS
  * This will create a directory tree, called llvm.  Eg: \dotnet\llvm\



* Clone LLILC to your PC.  Note that it is cloned
    into the tools sub-directory of the LLVM tree.
  * CD to your llvm/tools directory.  Eg: cd \dotnet\llvm\tools
  * Type: git clone https://github.com/dotnet/llilc
  * This will create a directory tree, called llilc.  
    Eg: \dotnet\llvm\tools\llilc\



* Install Python
  * Follow the instructions at [Python Downloads](https://www.python.org/downloads/)
  * Choose Python 3.4.2 for Windows



* Install CMake
  * Follow the instructions at [CMake Install](http://www.cmake.org/install/)
  * Select its defaults, except on the options page, select "Add CMake to
    the system PATH for all users"



* Install Visual Studio 2013
  * Follow the instructions at [Visual Studio](http://www.visualstudio.com/en-us/products/visual-studio-community-vs) to install the free Community edition of Visual Studio 2013)



* Create a Visual Studio Solution for LLVM + LLILC
  * Create a directory to hold the LLVM build output.  
    Eg: cd \dotnet & mkdir llvm-build & cd llvm-build
  * Type: cmake -G "Visual Studio 12 2013 Win64" ..\llvm
  * The key file this produces is: \dotnet\llvm-build\LLVM.sln



* Build LLVM + LLILC from Command Line
  * CD to your LLVM build directory.  
    Eg: cd \dotnet\llvm-build
  * Set up environment variables for compiler and linker:  
    "\Program Files (x86)\Microsoft Visual Studio 12.0\vc\vcvarsall.bat" x64
  * Start the build:  
    msbuild LLVM.sln /FileLogger /p:Configuration=Debug /p:Platform=x64
      /t:ALL_BUILD
  * If you have a multi-core machine, request a faster, parallel build by
    adding, for example, /m:4

