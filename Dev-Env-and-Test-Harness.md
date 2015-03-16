Development environment and regression test harness are created to help standardize some of the common development practice and provide regression testing ability. The script is located at LLIILC\test\LLILCEnv.ps1.

# Prerequisites
1. The following software are installed:
   Visual Studio 12.0, Git, CMake, Python, GnuWin32, and DiffMerge
2. LLVM and LLILC local repositories are created. The location of LLVM source has to be specified with environment variable LLVMSOURCE. LLILC repo can be placed in default location under LLVMSOURCE\tools.
It will be automatically picked up. The LLILC repo can also be placed out of the LLVM source tree. In this case, environment variable LLILCSOURCE has to be used to specify that location.
3. A default location will be used for LLVM build directory. You can override the location by specifying environmental variable LLVMBUILD. If LLILC source is at default location in tree, LLILC will be built as part of LLVM solution automatically. If LLILC is placed out of tree, a default LLILC build directory will be used. You can override the location by specifying environmental variable LLILCBUILD.
