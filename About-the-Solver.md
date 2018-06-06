# About the Solver
## Time step calculation

The time step value is stored in each cell which is used by the time
integrator for updating the values of the cell. In case of local time
stepping the time-step value may be different in each cell. In case
of global time stepping the time-step value is same in all the cells.
The time step for each cell is calculated by using the following formula.

![](https://latex.codecogs.com/gif.latex?%5CDelta%20t%3D%5Cfrac%7B%5Ctext%7Bvolume%20of%20the%20cell%7D%7D%7B%7B%5Cdisplaystyle%20%5Csum_%7Bfaces%7D%7D%5Ctext%7Barea%7D_%7Bface%7D%5Ctimes%28%5Ctext%7Bmax%20absolute%20eigenvalue%7D%29_%7Bface%7D%7D)

This is a conservative estimation of the possible time step to satisfy
the Courant-Fredrich-Lewy stability criteria. Therefore, even for a
explicit time integrator a Courant number of slightly larger than
1 will be stable. In this formula the value of volume of the cell
and area of faces are available, as it is calculated during initialization
of the mesh. The eigenvalues at the face will be dependent on the
current solution. Since a face has two cells (left and right) we need
to consider both the states. Given the governing equations and the
two states, we will have two values of maximum absolute eigenvalues
normal to the face. The larger of the two values is used in the formula.

In the algorithm it is assumed that the boundary ghost cells are updated,
therefore the average values for the left and right states for all
the faces are available. We can iterate through the cells and for
each cell iterate through the faces to calculate the maximum absolute
eigenvalues. However, doing this is inefficient as the face eigenvalues
for each face is calculated twice. Therefore, a variable for saving
the eigenvalue is introduced in the Face class which saves the normal
maximum eigenvalue for that face. So in the improved algorithm, we
iterate through all the faces (including boundary faces) once and
save the eigenvalues. Then the saved eigenvalues are used for calculation
of the time-step.

Two implementations for time step calculation are provided. The LocalTimeStep
class and the GlobalTimeStep class. The LocalTimeStep class saves
a different time step value for each cell and multiplies it with the
Courant number (scaling factor). The GlobalTimeStep class saves the
same value of time-step in each of the cell by using the minimum time-step
value in the mesh.

## Solution Reconstruction

In the finite volume method at any point in the solution we have the
average values of the conservative variables ![](https://latex.codecogs.com/gif.latex?W) inside each cell.
For calculation of the fluxes however we need to calculate the variables
at the interface. The process of reconstruction is to calculate an
approximate distribution function depending on the discrete values
available in the cells. The reconstructed distribution function has
to satisfy the cells average of the cell and must represent the local
behavior of the solution. So basically we are trying to reconstruct
a continuous, best-fit function using the discrete solution (cell
averages). Some of the desired properties of the reconstructed solution
are:

- Should maintain averages
- The reconstructed function must be within physically viable range (for example density cannot be negative)
- Must not cause oscillations in solutions

We can use any continuous function as a basis for reconstruction such
as polynomials (Taylors series), radial basis function, sinusoidal
(Fourier series). The most common functions used for reconstruction
is the polynomial function. Using the Taylors series expansion about
the centroid, ![](https://latex.codecogs.com/gif.latex?c), of the cell, the approximate function can be written as,

![](https://latex.codecogs.com/gif.latex?f%3Df_%7Bc%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bc%7D%5CDelta%20x&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bc%7D%5CDelta%20y&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bc%7D%5CDelta%20z%5C%5C%20&plus;%5Cfrac%7B1%7D%7B2%7D%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20x%5E%7B2%7D%7D%5Cright%7C_%7Bc%7D%5CDelta%20x%5E%7B2%7D&plus;%5Cfrac%7B1%7D%7B2%7D%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20y%5E%7B2%7D%7D%5Cright%7C_%7Bc%7D%5CDelta%20y%5E%7B2%7D&plus;%5Cfrac%7B1%7D%7B2%7D%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20z%5E%7B2%7D%7D%5Cright%7C_%7Bc%7D%5CDelta%20z%5E%7B2%7D%5C%5C%20&plus;%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20x%5C%2C%5Cpartial%20y%7D%5Cright%7C_%7Bc%7D%5CDelta%20x%5C%2C%5CDelta%20y&plus;%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20y%5C%2C%5Cpartial%20z%7D%5Cright%7C_%7Bc%7D%5CDelta%20y%5C%2C%5CDelta%20z&plus;%5Cleft.%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20x%5C%2C%5Cpartial%20z%7D%5Cright%7C_%7Bc%7D%5CDelta%20x%5C%2C%5CDelta%20z&plus;%5Ccdots)

This series continues for higher order approximations. In general,
we can write,

![](https://latex.codecogs.com/gif.latex?f%3Df_%7Bc%7D&plus;%5Csum_%7Bi%3D1%7D%5E%7B3%7D%5Cleft.%5Cpartial_%7Bi%7Df%5Cright%7C_%7Bc%7D%5Cleft%28x_%7Bi%7D-x_%7Bic%7D%5Cright%29&plus;%5Cfrac%7B1%7D%7B2%7D%5Csum_%7Bi%2Cj%3D1%7D%5E%7B3%7D%5Cleft.%5Cpartial_%7Bij%7Df%5Cright%7C_%7Bc%7D%5Cleft%28x_%7Bi%7D-x_%7Bic%7D%5Cright%29%5Cleft%28x_%7Bj%7D-x_%7Bjc%7D%5Cright%29%5C%5C%20&plus;%5Cfrac%7B1%7D%7B3%21%7D%5Csum_%7Bi%2Cj%2Ck%3D1%7D%5E%7B3%7D%5Cleft.%5Cpartial_%7Bijk%7Df%5Cright%7C_%7Bc%7D%5Cleft%28x_%7Bi%7D-x_%7Bic%7D%5Cright%29%5Cleft%28x_%7Bj%7D-x_%7Bjc%7D%5Cright%29%5Cleft%28x_%7Bk%7D-x_%7Bkc%7D%5Cright%29&plus;%5Ccdots)

In the above equation, ![](https://latex.codecogs.com/gif.latex?x_%7B1%7D%3Dx), ![](https://latex.codecogs.com/gif.latex?x_%7B2%7D%3Dy), ![](https://latex.codecogs.com/gif.latex?x_%7B3%7D%3Dz) and ![](https://latex.codecogs.com/gif.latex?%5Cpartial_%7Bi%7Df%3D%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x_%7Bi%7D%7D),
![](https://latex.codecogs.com/gif.latex?%5Cpartial_%7Bij%7Df%3D%5Cfrac%7B%5Cpartial%5E%7B2%7Df%7D%7B%5Cpartial%20x_%7Bi%7D%5Cpartial%20x_%7Bj%7D%7D), ![](https://latex.codecogs.com/gif.latex?%5Cpartial_%7Bijk%7Df%3D%5Cfrac%7B%5Cpartial%5E%7B3%7Df%7D%7B%5Cpartial%20x_%7Bi%7D%5Cpartial%20x_%7Bj%7D%5Cpartial%20x_%7Bk%7D%7D).
To represent the above approximation function for a cell, in a program,
we need to only save the derivatives as the form of the function is
known.

For every cell we need to calculate the reconstructed function based
on the local average distribution. The flux through the cell faces
is dependent on both the left and right cell of the face. Therefore,
the reconstruction has to be carried out for the complete domain and
the function for all cells needs to be stored. The cell object in
a program needs to provide a variable for saving the function. Once
the base function and its order is chosen (like Taylor's series in
this case) the number of coefficients gets fixed. In other words,
once the reconstructing algorithm (the class) knows about the number
of coefficient it needs.

In the code therefore a 2-dimensional array is provided by the cell
object to store the coefficients. The size of the array is ![](https://latex.codecogs.com/gif.latex?N%5Ctimes%3F),
where ![](https://latex.codecogs.com/gif.latex?N) is the number of equations in the governing equation and
the second size ![](https://latex.codecogs.com/gif.latex?%3F) is decided by the reconstruction algorithm in
class-constructor. This mechanism is versatile as the coefficients
may be used to save any type of coefficients not just derivatives
(as is the case with Taylors series). In general we can use Fourier
series, radial basis function or even ENO / WENO type reconstruction
algorithm.

Since at the time of cell object creation the number of conservative
variables, ![](https://latex.codecogs.com/gif.latex?N), is known, the cell can therefore create a 2D array
with ![](https://latex.codecogs.com/gif.latex?N) rows. Depending on the type of cell and the order of reconstruction,
the reconstructor class at the time of creation can set up the size
of columns of the 2D array as per its requirement.
