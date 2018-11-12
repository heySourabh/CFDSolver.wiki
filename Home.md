# Welcome to the CFDSolver wiki!

This software is designed to solve a class of system of Partial Differential Equations (PDE) similar to transient Navier-Stokes equations in fluid dynamics. The generic form of such a PDE can be written as:

![](https://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cpartial%20W%7D%7B%5Cpartial%20t%7D&plus;%5Cfrac%7B%5Cpartial%20F_%7BC%7D%7D%7B%5Cpartial%20x%7D&plus;%5Cfrac%7B%5Cpartial%20G_%7BC%7D%7D%7B%5Cpartial%20y%7D&plus;%5Cfrac%7B%5Cpartial%20H_%7BC%7D%7D%7B%5Cpartial%20z%7D%3D%5Cfrac%7B%5Cpartial%20F_%7BD%7D%7D%7B%5Cpartial%20x%7D&plus;%5Cfrac%7B%5Cpartial%20G_%7BD%7D%7D%7B%5Cpartial%20y%7D&plus;%5Cfrac%7B%5Cpartial%20H_%7BD%7D%7D%7B%5Cpartial%20z%7D&plus;S)

Here, ![](https://latex.codecogs.com/gif.latex?W) is the unknown variable vector; ![](https://latex.codecogs.com/gif.latex?F_C), ![](https://latex.codecogs.com/gif.latex?G_C), ![](https://latex.codecogs.com/gif.latex?H_C) are the convective flux vectors; ![](https://latex.codecogs.com/gif.latex?F_D), ![](https://latex.codecogs.com/gif.latex?G_D), ![](https://latex.codecogs.com/gif.latex?H_D) are the diffusive flux vectors; ![](https://latex.codecogs.com/gif.latex?S) is the source vector. ![](https://latex.codecogs.com/gif.latex?t) is the time variable; ![](https://latex.codecogs.com/gif.latex?x), ![](https://latex.codecogs.com/gif.latex?y), ![](https://latex.codecogs.com/gif.latex?z) are the space variables.

The space has to be divided into parts of required resolution using any meshing software and then converted to the native mesh format. Two mesh file formats are supported.
1. Structured mesh (1D, 2D and 3D) with file extension `.cfds`
2. Unstructured mesh (2D and 3D) with file extension `.cfdu`

Both file formats support ASCII and BINARY modes for writing the data. The BINARY mode can be used for very large mesh files to save space and file input/output time.

The line ending is indicated using *unix* style `\n`   character.

In **ASCII** mode, the percent symbol `%` can be used for commenting. The text after `%` symbol, in a line, will be ignored.

In **ASCII** mode, blank lines are ignored.

Results of lid-driven cavity (Re=100) - Plotted using Paraview:
- 2 dimensional structured mesh (32x32)
![](img/li_driven_cavity_2d.png)

- 3 dimensional structured mesh (32x32x32)
![](img/li_driven_cavity_3d.png)

Animation of vortex shedding in wake of a cylinder:
 - Re: 120
 [![](img/snapshot_flow_over_cylinder.png)](https://youtu.be/Y4dijdfzkU8)

## Read Further:
[Mesh File Formats](https://github.com/heySourabh/CFDSolver/wiki/Mesh-File-Formats)<br>
[Solver Details](https://github.com/heySourabh/CFDSolver/wiki/About-the-Solver)
