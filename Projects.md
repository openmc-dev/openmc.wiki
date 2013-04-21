## Low Effort

### GUI for Interactive Plotting

We have successfully utilized PyQt to develop an application to plot mesh tally results. The same approach could be used to develop an interactive geometry plotting tool.

### Validation and Verification

With any large scale code, it is important to ensure that the physics modeling is being performed correctly. This is usually done by comparison of results to experimentally known values. We already have over 100 OpenMC models from the MCNP Extended Criticality Benchmark Suite, but the International Handbook of Evaluated Criticality Safety Benchmark Experiments contains many more problems that we do not have models for.

Another important aspect of validating a code is to make sure that mistakes in user input are handled gracefully, i.e. a useful error message is output instead of a segmentation fault or other exception. We need someone to go through user input "trying" to break the code in order to see what problems arise.

## Medium Effort

### MITR Model Construction

The geometry capabilities in OpenMC should now be sufficient to model the MITR. This project would have the student build a model of the MITR using the MCNP model as a starting point.

### Effectiveness of Survival Biasing

While survival biasing is available in OpenMC, we have never studied its effectiveness for various problems. This project would involve comparing figure-of-merit for various classes of problems with and without survival biasing and as a function of the cutoff and survival weights.

### Shared-Memory Parallelism

We have a branch called threading that implements shared-memory parallelism via OpenMP compiler directives. However, it is long out-of-date, so it needs to be brought up to date and then tested with various compilers.

### Short Collision Time Approximation

### Fictitious ACE Library

### Calculation of Kinetics Parameters

Many users of Monte Carlo codes need the capability to calculate the effective delayed neutron fraction, the prompt neutron removal time, and the mean generation time. This project will involve implementing a method to calculate these parameters.

### CMFD Adjoint Kinetics Parameters

### Logarithmic Mapped Energy Grid

## Large Effort

### Generation of ENDF/B-VII.1 Cross Sections

Currently, we rely on cross sections distributed with MCNP or SERPENT. It would be nice to generate our own cross section set using NJOY with the latest ENDF/B-VII.1 data.

### Rewrite XML parser

Currently, OpenMC parses XML input files using the xml-fortran system developed by Arjen Markus. One of the downsides of this system is that it relies on a fixed template for each file rather than a standard API for processing the file like DOM or SAX. This project will involve writing a DOM or SAX parser in Fortran that can be used by OpenMC or other projects.

### Automatic Determination of Cell Volumes

The capability to calculate cell volumes is both an essential and non-trivial capability. It can generally be broken down into three types of calculations:

1. Rotationally symmetric bodies
2. Arbitrary polyhedra
3. All others (which must be calculated stochastically)

The algorithm for calculating cell volumes is outlined in LA-8113-MS.

### Tracking on Mesh Geometry

This could possibly be done through MOAB/DAGMC.

### Autodocumentation via sphinx-fortran-extension

### Hexagonal Lattice Capability

Currently, OpenMC only supports rectangular lattices. This project would involve implementing the capability to model hexagonal lattice structures.

### CMFD via Direct Sparse Matrix Solve
