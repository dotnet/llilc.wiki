The LLVM-MSILC project is a structured as a subproject of LLVM so we are using the same coding conventions as LLVM. The LLVM coding conventions are at <http://llvm.org/docs/CodingStandards.html>.

In particular <http://llvm.org/docs/CodingStandards.html#commenting> has guidelines for commenting code and using Doxygen markup. For a complete description of Doxygen markup see <>.

We can summarize these as follows:

* Use the "///" style of comment unless that file is written in C or may be included into a C file.

* For Doyxygen markup, use the "\" form, e.g. \brief, rather than the "@" form, e.g. @brief.

* Use the \file command to turn the standard file header into a file-level comment.

* Include descriptive \brief paragraphs for all public interfaces (public classes, member and non-member functions). Explain API use and purpose in \brief paragraphs, don’t just restate the information that can be inferred from the API name. Put detailed discussion into separate paragraphs.

* To refer to parameter names inside a paragraph, use the \p name command. Don’t use the \arg name command since it starts a new paragraph that contains documentation for the parameter.

* Wrap non-inline code examples in \code ... \endcode.

* To document a function parameter, start a new paragraph with the \param name command. If the parameter is used as an out or an in/out parameter, use the \param [out] name or \param [in,out] name command, respectively.

* To describe function return value, start a new paragraph with the \returns command

* For public classes and class members, put the Doxygen comments in the header file. For private classes or members put the comments in the implementation file.

In addition to these recommendations from the LLVM coding standards I have the following recommendations:

* Doxygen supports Markdown, so use it in your comments when it can do what you want. See <http://www.stack.nl/~dimitri/doxygen/manual/markdown.html>

* In order to provide greater logical clarity on the semantics of classes and methods I suggest using the Doxygen 
    [\pre](http://www.stack.nl/~dimitri/doxygen/manual/commands.html#cmdpre), 
    [\post](http://www.stack.nl/~dimitri/doxygen/manual/commands.html#cmdpost), 
    and [\invariant](http://www.stack.nl/~dimitri/doxygen/manual/commands.html#cmdinvariant) 
    [special commands](http://www.stack.nl/~dimitri/doxygen/manual/commands.html) to specify method preconditions and postconditions and class invariants.