LLILC's test harness uses CoreCLR's test assets and provides a LLILC-specific wrapper above it. The test harness is located at llilc\test. Please add this path to your PATH environment variable before using it.

There are three steps in LLILC testing: building tests, running tests, checking results.
* Building tests:
Building tests is performed with CoreCLR script directly. A coreclr build automatically performs building tests. If it is done already, you can choose to skip this step. If you want to build test as a separate step, do the following:

 ```
cd C:\coreclr\tests
buildtest.cmd clean
 ```
See https://github.com/dotnet/coreclr/wiki/Test-instructions for more information.

* Running tests:
Use llilc_runtest.py to run tests. It provides a layer of wrapping around CoreCLR runtest script. With specified LLILC JIT and pre-built CoreCLR runtime, llilc_runtest runs CoreCLR testing. You can choose to create a running result if you want to. The result contains LLILC specific dumps: per function summary or detailed LLVM IR dumps for each function in the test cases. You need to run this script from coreclr\tests directory.
 ```
cd C:\coreclr\tests
llilc_runtest -d verbose -j C:\llvm-build\bin\Debug\llilcjit.dll -c C:\coreclr\bin\Product\Windows_NT.x64.Debug -r C:\results\base 
 ```
llilc_runtest --help for more information.

* Checking results:
This step is LLILC-specific. Because LLILC is still under early stage of development, we need to guarantee that any function that was successfully jitted by LLILC is not broken by your change. Script llilc_checkpass is used.
 ```
llilc_runtest -b C:\results\base -d C:\results\diff
 ```
llilc_checkpass for more information.





The LLILC test scripts are located at llilc\test, including llilc_runtest.py and llilc_checkpass.py. 