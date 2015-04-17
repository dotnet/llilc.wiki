**NOTE:** The instructions on this page are obsolete.  You can find current build instructions on the Getting Started pages (for [[Windows|Getting-Started-For-Windows]] or [[Linux and OS X|Getting-Started-For-Linux-and-OS-X]]), and current test instructions on the [[Testing]] page.


***


Development environment and regression test harness are created to help standardize some of the common development practice and provide regression testing ability. The script is located at LLILC\test\LLILCEnv.ps1.

# Prerequisites
1. The following software are installed:
   Visual Studio 12.0, Git, CMake, Python, GnuWin32, and DiffMerge
2. LLVM and LLILC local repositories are created. The location of LLVM source has to be specified with environment variable LLVMSOURCE. LLILC repo can be placed in default location under LLVMSOURCE\tools.
It will be automatically picked up. The LLILC repo can also be placed out of the LLVM source tree. In this case, environment variable LLILCSOURCE has to be used to specify that location.
3. A default location will be used for LLVM build directory. You can override the location by specifying environmental variable LLVMBUILD. If LLILC source is at default location in tree, LLILC will be built as part of LLVM solution automatically. If LLILC is placed out of tree, a default LLILC build directory will be used. You can override the location by specifying environmental variable LLILCBUILD.
4. Under the hood, LLILC uses CoreCLR's test assets and a CoreCLR Runtime paired with LLILC JIT for testing. The two parts are downloaded automatically with environment initialization and put in a default location. You can override the location by specifying environment variable LLILCTESTRESULT.

# Environment Initialization
1. Create a shortcut to powershell and specify your initialization script. For example, create the shortcut with the following target : C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -nologo -noexit -executionpolicy remotesigned -c . { C:\yourpathto\LLILC-init.ps1 Ret title "LLILC Term" }
2. LLILC-init.ps1 is supposed to customize environment variables as you want. If LLILC source is in tree, it should finally invoke "& $Env:LLVMSOURCE\tools\LLILC\test\LLILCEnv.ps1". If out of tree, invoke "& $Env:LLILCSOURCE\test\LLILCEnv.ps1".
3. LLILCEnv.ps1 validates your software installations and environment variables. It completes the rest of the development environment and test harness setup, including obtaining or updating CoreCLR test assets and CoreCLR runtime etc. Environment settings are reported. 
5. LLILCEnv.ps1 provides a list of commands for daily development and testing purpose. Use llilc to list all available commands. Use CheckEnv for a list of environment setting.

# Building
In the first time you started development or once in a while, you may want to perform a BuildAll command. BuildAll will configure and build LLVM and LLILC. LLVM solution file LLVM.sln will be created in LLVMBUILD directory by configuring LLVM. If LLILC source is in tree, LLILC JIT project is included in this solution file. If out of tree, a separate LLILC solution file LLILC.sln will be created in LLILCBUILD directory. LLILCJit.dll will be built in the corresponding directory in LLVMBUILD directory if in tree or LLILCBUILD directory if out of tree, based on Arch and Build. This dll file will be automatically copied into corresponding place in CoreCLR Runtime directory. Default value is x64 for Arch and Debug for Build.

Example: BuildAll -Arch x64 -Build Debug -Parallel $True

It is not always necessary to perform a heavy-weight BuildAll command during development. If you made some changes to LLILC only, you just need to do a light-weight Build command. It will only build the LLILCJit.dll and copy it into CoreCLR Runtime directory.
 
Example: Build -Build Debug

# Building Test
CoreCLR test assets divide regression testing process into two steps: build test and run test. During building test, it will create necessary batch files or shell files for each regression test so that regression test could be run. The built test files are located at LLILCTestResult\CoreCLRTestAssets\coreclr\binaries.

Example: BuildTest -Arch x64 -Build Release

Build option determines which version of CoreCLR Runtime to use during BuildTest. __As of now, only release version of CoreCLR Runtime is available. Debug version of CoreCLR Runtime support will be added when it is available. You can run either debug or release version of LLILC JIT with release version of CoreCLR Runtime.__ 
Because of this __'-Build Release'__ is currently the default flag in the BuildTest step.

# Running Test
Command RunTest is used to run regression test. LLILC regression suite source is located at LLILCTestResult\CoreCLRTestAssets\coreclr\tests\src\jit. It is a growing suite. LLILC generates different level of dump that are used for comparison to protect the work that have been achieved. 
* At NoDump level, LLILC does not generate any dump. 
* At Summary level, LLILC generates one line summary per jitted method.
* At Verbose level, LLILC generates full LLVM IR dump other than summary. 
 
You can specify a JIT that you want to run through -Jit parameter with full path to that JIT. With default value, the LLILCJit.dll currently in CoreCLR Runtime will be used. In case there is any dump generated that you want to keep for later comparison, you can specify a result name through -Result parameter. With default value, result is not kept. A directory with the specified name will be created under LLILCTestResult to hold the result. You can specify dump level through -Dump parameter.   
 
Example: RunTest -Arch x64 -Build Release -Jit FullPathToJit -Result ResultName -Dump Summary

Build option determines which version of CoreCLR Runtime to use during RunTest. As of now, only release version of CoreCLR Runtime is available. Debug version of CoreCLR Runtime support will be added when it is available. You can run either debug or release version of LLILC JIT with release version of CoreCLR Runtime.

# Checking Diff
It is developer's responsibility to guarantee that no previously successfully jitted methods failed with new development effort. And it is also developer's responsibility to guarantee that all new LLVM IR changes are benign. This can be achieved through checking the diffs between the results of a baseline runtest and a new runtest. Command CheckDiff is used for this purpose. Use switch -Summary to indicate if the results are summary results. Default means verbose results. With verbose CheckDiff, the return value is the number of result files that are different. With summary Checkdiff, the return value is the number of methods that were successfully jitted with baseline JIT but now fail with new JIT. The return value of zero means it passed the check. In this case, new JIT could pass more methods than baseline JIT. If there is any diff, the relevant result files are copied into LLILCTestResult\Compare directory. By specifying -UseDiffTool switch, DiffMerge will be automatically popped up for the diffs. 
 
Example: CheckDiff -Base BaseResultName -Diff DiffResultName -Summary -UseDiffTool

Because the dumps are usually very big, no standard result are kept in GitHub for this purpose. Developer has to pre-create their baseline for later comparison. 

# Use Cases
## Developer Usage
1. Update your master to latest master
2. Build your baseline JIT: BuildAll or Build
3. Create a summary baseline: RunTest -Jit baseline-jit -Result SummaryBase -Dump Summary
4. Create a verbose baseline: RunTest -Jit baseline-jit -Result VerboseBase -Dump Verbose
5. Create your own branch
6. Do the new development or fix issues
7. Build your new JIT: Build
8. RunTest -Jit new-jit  
   If failed with overall pass/failure and no dump, back to step 6 for fixing.
9. RunTest -Jit new-jit -Result SummaryDiff -Dump Summary
10. CheckDiff -Base SummaryBase -Diff SummaryDiff -Summary -UseDiffTool  
   If failed with summary, find out which method is a new failure, back to step 6 for fixing.
11. RunTest -Jit new-jit -Result VerboseDiff -Dump Verbose
12. CheckDiff -Base VerboseBase -Diff VerboseDiff -UseDiffTool  
   If any LLVM IR diff is not benign, back to step 6 for fixing.
13. Ready for a pull request. 

## Lab PR Usage
RunTest   
Lab PR usage is most simplified version. It only checks for overall pass/fail and does not keep any result.

## Lab Nightly Usage
1. RunTest -Jit last-known-good-jit -Result SummaryBase -Dump Summary   
   or a summary result of running last-know-good-jit is kept in SummaryBase
2. RunTest -Jit latest-jit -Result SummaryDiff -Dump Summary   
3. CheckDiff -Base SummaryBase -Diff SummaryDiff -Summary  
4. If CheckDiff result is zero, mark latest-jit as last-known-good-jit. Result SummaryDiff could be kept as SummaryBase.
5. If CheckDiff result is not zero, send out failure notice to branch owner. Branch owner should analyze the case and bring relevant developer for fixing.
