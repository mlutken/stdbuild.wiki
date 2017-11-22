Welcome to the stdbuild wiki!

For now this is the main design scratchpad.

## Example projects
[[Intermediate json format|compile-commands-json]]


* mysimple-program-project
  * **mybaselib**: Collections of source and header files. Will automatically create a mybaselib/.a/.lib/.so
    * **test**: unit tests. All files containing a main function or known macro that creates a main will be compiled to an executable. The names will be the same as the each source file. A single "stdbuild --run-tests" will execute all tests in the project.
  * **myprogramlib** : Same as above. Will automatically create a myprogramlib/.a/.lib/.so But we assume that myprogramlib "depends"/uses stuff from mybaselib. So we record that this library depends on mybaselib. We detect this by examining #include statements like #include <mybaselib/someheader.h> in the source files in this library.
    * **test** : Again unit tests
  * **myprogram**: One or more source files each with a main, which will be compiled and linked against both the libraries. 
    * **myprogram.cpp**: The program for example does an #include <myprogramlib/myclass.h>, which we interpret as we need to set include path to 'myprogramlib' and to link against  myprogramlib/.a/.lib/.so. And since myprogramlib "depends" on mybaselib we add 'mybaselib' to the include path and we also link against mybaselib/.a/.lib/.so







