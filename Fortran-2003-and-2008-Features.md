In order to compile OpenMC, you must use a compiler which supports the following Fortran 2003/2008 features. Most modern compilers completely implement Fortran 95 and at least a subset of Fortran 2003 and 2008. The latest Intel, gfortran, and PGI compilers are known to support all of the following features.

## Fortran 2003

* Intrinsic modules
  * [ISO_FORTRAN_ENV](http://gcc.gnu.org/onlinedocs/gfortran/ISO_005fFORTRAN_005fENV.html)
* Intrinsic procedures
  * [COMMAND_ARGUMENT_COUNT](http://gcc.gnu.org/onlinedocs/gfortran/COMMAND_005fARGUMENT_005fCOUNT.html)
  * [GET_COMMAND_ARGUMENT](http://gcc.gnu.org/onlinedocs/gfortran/GET_005fCOMMAND_005fARGUMENT.html)
  * [GET_ENVIRONMENT_VARIABLE](http://gcc.gnu.org/onlinedocs/gfortran/GET_005fENVIRONMENT_005fVARIABLE.html)
  * [MOVE_ALLOC](http://gcc.gnu.org/onlinedocs/gfortran/MOVE_005fALLOC.html)
* Recursive I/O
* Type-bound procedures
* Array constructors using [...] instead of (/.../)

## Fortran 2008

* Intrinsic procedures
  * [ERFC](http://gcc.gnu.org/onlinedocs/gfortran/ERFC.html)
  * [STORAGE_SIZE](http://gcc.gnu.org/onlinedocs/gfortran/STORAGE_005fSIZE.html)
* ERROR STOP statement
* NEWUNIT= specifier on OPEN statement
