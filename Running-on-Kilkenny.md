OpenMC has already been configured and installed on Kilkenny so you will not need to copy the source and compile the code yourself. OpenMC is available at

    /home/shared/openmc/

In order to run a simulation on kilkenny, you will need to submit a job through the Torque/PBS job scheduler. this is done by having a PBS script file, an example of which is shown below:

    #!/bin/sh
    
    #######################################
    # Specify nodes, processors per node,
    # and maximum running time
    #######################################
    
    #PBS -l nodes=4:ppn=8
    #PBS -l walltime=12:00:00
    #PBS -j oe
    
    # Change directory to the path where the script is
    cd $PBS_O_WORKDIR
    PATH=$PBS_O_PATH
    
    # Set the path to the openmc executable
    export OPENMC=/home/shared/openmc/src/openmc
    
    # Set the path to the directory with your model
    export MODEL=/home/romano/benchmarks/mc-performance/openmc
    
    # Run OpenMC with the specified number of processors
    /opt/mpich2/1.5rc3-intel/bin/mpiexec -rmk pbs $OPENMC $MODEL

This file would submit a job for 32 processors for 12 hours. If the actual time of the job exceeds 12 hours, it will be killed. You just need to replace the MODEL variable with the directory containing your XML input files. If the name of your pbs file is openmc.pbs, you then submit it with the command:

    qsub openmc.pbs