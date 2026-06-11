Welcome to the IFEM wiki. Your guide to everything on IFEM.

## Introduction

**IFEM** is an object-oriented toolbox for implementing isogeometric finite element
solvers for linear and nonlinear partial differential equations.
The toolbox was developed through the ICADA project at SINTEF Digital.
The purpose of this code is to serve as a common base for isogeometric PDE-solvers,
using splines and NURBS as basis functions in the finite element formulations.
The toolbox contains methods for doing linear and non-linear, stationary and
dynamic time-domain analyses, as well as eigenvalue analyses.

## Module overview

The **IFEM** toolbox is organized into a set of modules through C++ class hierarchies.
The core module (this repository) contains the general finite elment algorithms
for assembling the algebraic system of equations resulting from the discretization
of the PDEs, and various simulation drivers for conducting the time integration
for transient problems.

The physical domain of the problem to be solved are divided into "patches", where
each patch typically is described by a splines, NURBS, or LR B-splines object.
These patches then serve as the basis functions for representing the geometry
and solution fields.
The solution fields may use the same basis as the geometry or have their own.
The splines objects can be created using the [Splipy](https://github.com/SINTEF/Splipy) tool.

The physical problem-dependent data and methods is accessed via an abstract
interface class (the Integrand) through which the application programmer can
implement the weak form of the underlying finite element problem.
Various modules for solving different problems exist as separate github projects.
See [below](#ifem-applications) for some sample applications.

To start using **IFEM** you will first need to clone and compile the core library
followed by either making your own applications or downloading existing ones.
The default location to put these applications is in the `Apps` folder of your local clone.

***

## Compiling IFEM
- See [README.md](https://github.com/OPM/IFEM/blob/master/README.md)

## Using IFEM
- [General input file format](General-input-format "wikilink")
- [Symbolic expression support](Expression-functions "wikilink")
- [Parallel computations](Parallel-computations "wikilink")

## Developing in IFEM
- [Source code documentation](https://opm.github.io/IFEM)
- [Regression testing in IFEM](Test-suite "wikilink")

## Authors
- [The responsible parties](People "wikilink")

***

## IFEM applications

### [Poisson](https://github.com/OPM/IFEM-Poisson)

Poisson solvers. Used to model electric potential, temperature distribution and a wide range of other applications.

<img src="DipolePoisson.png" width="600px"/>

### [Darcy](https://github.com/OPM/IFEM-Darcy)

Darcy solvers. Used to model flow in porous media.

<img src="DarcyPipe.png" width="600px"/>

### [Elasticity](https://github.com/OPM/IFEM-Elasticity/wiki)

Linear and nonlinear elasticity solvers.
Covers a wide range of formulations, beam elements, thin shell elements and solids.
Features linear-elastic and hyperelastic materials as well as plasticity.

<img src="PipeJoint-vibration.png" width="600px"/>

### [Poro-Elasticity](https://github.com/OPM/IFEM-PoroElasticity)

Solver for the poro-elasticity equations.
This requires the [Elasticity](#Elasticity) application above.

### [Open Fracture](https://github.com/OPM/IFEM-OpenFrac)

Solver for fracture dynamics.
This requires the [Elasticity](#Elasticity) application above.

<img src="Fracture.png" width="600px"/>

### [Thermo-Elasticity](https://github.com/OPM/IFEM-ThermoElasticity)

Solver for thermo-elastic problems.
This couples the [Elasticity](#Elasticity) solver (which is required) with a heat conduction solver.

### [Advection-Diffusion](https://github.com/OPM/IFEM-AdvectionDiffusion)

Solver for the advection-diffusion equation.
This is used to model continuum transport given by two effects: dispersion (diffusion) and convection (advection).

## IFEM infrastructure

You might also appreciate the following stand-alone applications which makes working with IFEM on a day-to-day basis a little easier. While none of these are required, they are encouraged.

### [GPM](https://github.com/sintefmath/IFEM-GPM)

Grid-property modeler. This is a package to resolve any topology arising in a multi-patch models so you don't have to specify this by hand.

### [Splipy](https://github.com/sintef/splipy)

Scripting language to create and manipulate spline objects in python. Very convenient for the creation of complex geometries.

<img src="Geometry.png" width="600px"/>

### [SplineGUI](https://github.com/VikingScientist/SplineGUI)

Graphical user-interface to visualize geometry files.
Also allows the user to set boundary conditions by point & click.
