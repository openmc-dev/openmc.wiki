## Validation and Verification

With any large scale code, it is important to ensure that the physics modeling is being performed correctly. This is usually done by comparison of results to experimentally known values. As a first step, we would like to build all 119 problems in the MCNP Extended Criticality Benchmark Suite as well as a few other important benchmark models.

Another important aspect of validating a code is to make sure that mistakes in user input are handled gracefully, i.e. a useful error message is output instead of a segmentation fault or other exception. We need someone to go through user input "trying" to break the code in order to see what problems arise.

## Generation of ENDF/B-VII.1 Cross Sections

Currently, we rely on cross sections distributed with MCNP or SERPENT. It would be nice to generate our own cross section set using NJOY with the latest ENDF/B-VII.1 data.

## Geometry Enhancements

There are a variety of enhancements to be made in the handling of geometry, namely: support for hexagonal lattices, non-simple cells, universe transformations, and void cells.

## Calculation of Kinetics Parameters

Many users of Monte Carlo codes need the capability to calculate the effective delayed neutron fraction, the prompt neutron removal time, and the mean generation time. This project will involve implementing a method to calculate these parameters.

## Rewrite XML parser

Currently, OpenMC parses XML input files using the xml-fortran system developed by Arjen Markus. One of the downsides of this system is that it relies on a fixed template for each file rather than a standard API for processing the file like DOM or SAX. This project will involve writing a DOM or SAX parser in Fortran that can be used by OpenMC or other projects.

## Automatic Determination of Cell Volumes

The capability to calculate cell volumes is both an essential and non-trivial capability. It can generally be broken down into three types of calculations:

1. Rotationally symmetric bodies
2. Arbitrary polyhedra
3. All others (which must be calculated stochastically)

The algorithm for calculating cell volumes is outlined in LA-8113-MS.

## MITR Model Construction

The geometry capabilities in OpenMC are almost to the point of being able to model the MITR. This project would have the student build a model of the MITR using the MCNP model as a starting point.

## Windows Port

So far we have only tested on Linux and Mac OS X. It would be nice to get OpenMC running on Windows to see if any issues arise.

## Tracking on Mesh Geometry

This could possibly be done through MOAB/DAGMC.