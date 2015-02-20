LLILC is an Open-Source project that Compiles msIL (.NET) code to native binary, using the LLVM compiler framework.  We pronounce it "lilac"

The project will provide both a JIT ("Just-In-Time") compiler and an AOT ("Ahead-Of-Time") compiler.  These will form part of the toolchain that allows C# code to run on platforms other than Windows.  

The JIT, of course, must execute on the platform the code is running on.  The AOT, by contrast, can run on any of several platforms (the "host" platform), generating binary code that will executes on what is called the "target" platform.

Initial hosts are Windows, Linux and Mac OS X; initial targets are Linux and Mac OS X.

For more background on the .NET Architecture, see http://www.ecma-international.org/publications/standards/Ecma-335.htm

