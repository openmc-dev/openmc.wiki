The Blue Gene/P system at ANL is configured to work best with the IBM XL compilers. To compile OpenMC on the Blue Gene/P, use the following make command:

    make MACHINE=bluegene

The cross section libraries we have are little-endian which means that you must alert the compiler of this as otherwise it will treat all data as big-endian. When submitting your job, add the following to the qsub line:

    --env XLFRTEOPTS=ufmt_littleendian=7

You will also need to make sure that your XML files are in the /intrepid-fs0/users/_yourusername_/persistent/ directory since trying to submit your run from your normal home directory will cause the run to abort (Killed by signal 11).