Make the following change in openmc/src/Makefile:

     ifeq ($(COMPILER),ibm)
    -  F90 = xlf2003
    -  F90FLAGS := -WF,-DNO_F2008
    +  F90 = /bgsys/drivers/ppcfloor/comm/xl/bin/mpixlf2003
    +  F90FLAGS := -WF,-DNO_F2008,-DMPI -O3

In openmc/src/xml-fortran/Makefile, add the following line:

    override F90 = xlf2003

When submitting your job, add the following to the qsub line:

    --env XLFRTEOPTS=ufmt_littleendian=7
