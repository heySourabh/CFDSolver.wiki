# Welcome to the CFDSolver wiki!

This software is designed to solve a class of system of Partial Differential Equations (PDE) similar to transient Navier-Stokes equations in fluid dynamics. The generic form of such a PDE can be written as:

![](https://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cpartial%20W%7D%7B%5Cpartial%20t%7D&plus;%5Cfrac%7B%5Cpartial%20F_%7BC%7D%7D%7B%5Cpartial%20x%7D&plus;%5Cfrac%7B%5Cpartial%20G_%7BC%7D%7D%7B%5Cpartial%20y%7D&plus;%5Cfrac%7B%5Cpartial%20H_%7BC%7D%7D%7B%5Cpartial%20z%7D%3D%5Cfrac%7B%5Cpartial%20F_%7BD%7D%7D%7B%5Cpartial%20x%7D&plus;%5Cfrac%7B%5Cpartial%20G_%7BD%7D%7D%7B%5Cpartial%20y%7D&plus;%5Cfrac%7B%5Cpartial%20H_%7BD%7D%7D%7B%5Cpartial%20z%7D&plus;S)

Here, ![](https://latex.codecogs.com/gif.latex?W) is the unknown variable vector; ![](https://latex.codecogs.com/gif.latex?F_C), ![](https://latex.codecogs.com/gif.latex?G_C), ![](https://latex.codecogs.com/gif.latex?H_C) are the convective flux vectors; ![](https://latex.codecogs.com/gif.latex?F_D), ![](https://latex.codecogs.com/gif.latex?G_D), ![](https://latex.codecogs.com/gif.latex?H_D) are the diffusive flux vectors; ![](https://latex.codecogs.com/gif.latex?S) is the source vector. ![](https://latex.codecogs.com/gif.latex?t) is the time variable; ![](https://latex.codecogs.com/gif.latex?x), ![](https://latex.codecogs.com/gif.latex?y), [](https://latex.codecogs.com/gif.latex?z) are the space variables.

The space has to be divided into parts of required resolution using any meshing software and then converted to the native mesh format. Two mesh file formats are supported.
1. Structured mesh (1D, 2D and 3D) with file extension `.cfds`
2. Unstructured mesh (2D and 3D) with file extension `.cfdu`

Both file formats support ASCII and BINARY modes for writing the data. The BINARY mode can be used for very large mesh files to save space and file input/output time.

The line ending is indicated using *unix* style `\n`   character.

In **ASCII** mode, the percent symbol `%` can be used for commenting. The text after `%` symbol, in a line, will be ignored.

In **ASCII** mode, blank lines are ignored.

## File format for ASCII (numbers written as characters):
### Structured Mesh
An example of structured mesh is given below.
```Matlab
% Mesh description
dimension = 3  % 1, 2 or 3
mode = ASCII   % ASCII or BINARY
xi = 3         % for dimension 1, 2 and 3
eta = 2        % for dimension 2 and 3
zeta = 5       % for dimension 3 only

% mesh point co-ordinates below (x y z) 
% separated by one or more spaces (delimited using "\\s+").
1.00000000000000000000    0.49999999999999956000    2.33012701892219360000   
4.75000000000000000000    0.49999999999999956000    2.33012701892219360000   
8.50000000000000000000    0.49999999999999956000    2.33012701892219360000   
12.25000000000000000000   0.49999999999999956000    2.33012701892219360000   
16.00000000000000000000   0.49999999999999956000    2.33012701892219360000   
1.00000000000000000000    1.99999999999999960000    4.92820323027551000000   
4.75000000000000000000    1.99999999999999960000    4.92820323027551000000   
8.50000000000000000000    1.99999999999999960000    4.92820323027551000000   
12.25000000000000000000   1.99999999999999960000    4.92820323027551000000   
16.00000000000000000000   1.99999999999999960000    4.92820323027551000000   
1.00000000000000000000    2.76858475374113400000    -0.49647100247863360000  
4.75000000000000000000    2.76858475374113400000    -0.49647100247863360000  
8.50000000000000000000    2.76858475374113400000    -0.49647100247863360000  
12.25000000000000000000   2.76858475374113400000    -0.49647100247863360000  
16.00000000000000000000   2.76858475374113400000    -0.49647100247863360000  
1.00000000000000000000    5.62973560598581500000    0.40564639603418630000   
4.75000000000000000000    5.62973560598581500000    0.40564639603418630000   
8.50000000000000000000    5.62973560598581500000    0.40564639603418630000   
12.25000000000000000000   5.62973560598581500000    0.40564639603418630000   
16.00000000000000000000   5.62973560598581500000    0.40564639603418630000   
1.00000000000000000000    2.53153893518325020000    -4.11309130870349700000  
4.75000000000000000000    2.53153893518325020000    -4.11309130870349700000  
8.50000000000000000000    2.53153893518325020000    -4.11309130870349700000  
12.25000000000000000000   2.53153893518325020000    -4.11309130870349700000  
16.00000000000000000000   2.53153893518325020000    -4.11309130870349700000  
1.00000000000000000000    5.25046229629320000000    -5.38094609392559400000  
4.75000000000000000000    5.25046229629320000000    -5.38094609392559400000  
8.50000000000000000000    5.25046229629320000000    -5.38094609392559400000  
12.25000000000000000000   5.25046229629320000000    -5.38094609392559400000  
16.00000000000000000000   5.25046229629320000000    -5.38094609392559400000
```
A program loop for writing the co-ordinates for the above example will look like the following.
```java
for(xi = 0; xi < 3; xi++) {
    for(eta = 0; eta < 2; eta++) {
        for(zeta = 0; zeta < 5; zeta++) {
            double x = x(xi, eta, zeta);
            double y = y(xi, eta, zeta);
            double z = z(xi, eta, zeta);
            System.out.printf("%-20.15f %20.15f %20.15f\n", x, y, z);
        }
    }
}
```

### Unstructured Mesh
To be written
