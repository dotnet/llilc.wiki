# Here be dragons

Support for LLILC on Linux is still in its early stages. While the instructions below should get you up and running, the workflow is a bit rough around the edges and there are certainly holes with respect to what is supported. The most obvious missing piece is that without following the steps on the [CoreCLR wiki](https://github.com/dotnet/coreclr/wiki/Building-and-Running-CoreCLR-on-Linux) to obtain a version of mscorlib that is functional on Linux, there is no way to run or test the output of the LLILC build.

# Prerequisites

The prerequisites for building LLILC on Linux are mostly the same as the [prerequisites for building LLVM](http://llvm.org/docs/GettingStarted.html#software) with CMake, with some removals and additions (most notably a clone of [CoreCLR](https://github.com/dotnet/coreclr).

