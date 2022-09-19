# About the Solver

Most of the details are presented in our paper:  
[Computers & Fluids, Volume 244, 15 August 2022, 105570](https://doi.org/10.1016/j.compfluid.2022.105570)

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

### Least-Square method for calculation of solution gradient
As seen, the Taylors series approximation requires the value of gradient.
The gradients can be calculated numerically using various ways, like
the finite difference, Gauss divergence theorem, the least-square
approximation etc. Let us discuss the least-square method here. The
least-square approximation method is kind of an inverse method of
calculation of gradient for substitution into the Taylors series,
because it uses the Taylors series first to calculate the derivatives
but in a least-square sense. This statement will become clear once
we look at the method. To begin with, let us discard the second and
higher order terms in the Taylors series. This will simplify the derivation
as it will allow us to use the centroid point values in the Taylors
series, as the volume-average of any quantity inside the cell is equal
to the centroid value (can be proven using the definition of centroid
-- have a look at my GitHub repository on [Geometry Calculation](https://github.com/heySourabh/GeometryCalculations) for
some details).

Consider a cell ![](https://latex.codecogs.com/gif.latex?i) for which the gradient has to be estimated. The
cell ![](https://latex.codecogs.com/gif.latex?i) is surrounded by ![](https://latex.codecogs.com/gif.latex?N) neighboring cells ![](https://latex.codecogs.com/gif.latex?j%3D1%5Cdots%20N). The
neighbors is a set calculated by adding the collections of face neighbors
or node neighbors. Writing a Taylors series expansion about the centroid
of the cell ![](https://latex.codecogs.com/gif.latex?i), for approximating value at the centroid of neighbor
cell ![](https://latex.codecogs.com/gif.latex?j) gives,

![](https://latex.codecogs.com/gif.latex?f_%7Bj%7D%3Df_%7Bi%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7Bj%7D)

![](https://latex.codecogs.com/gif.latex?f_%7Bj%7D-f_%7Bi%7D%3D%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7Bj%7D)

![](https://latex.codecogs.com/gif.latex?%5CDelta%20f_%7Bj%7D%3D%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7Bj%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7Bj%7D)

where, ![](https://latex.codecogs.com/gif.latex?%5CDelta%20x_%7Bj%7D%2C%5CDelta%20y_%7Bj%7D%2C%5CDelta%20z_%7Bj%7D) are the ![](https://latex.codecogs.com/gif.latex?x%2Cy%2Cz)
components respectively of the vector from centroid of cell ![](https://latex.codecogs.com/gif.latex?i) to
centroid of cell ![](https://latex.codecogs.com/gif.latex?j). ![](https://latex.codecogs.com/gif.latex?f_%7Bj%7D) is the value at the centroid of cell
![](https://latex.codecogs.com/gif.latex?j). ![](https://latex.codecogs.com/gif.latex?f_%7Bi%7D) is the value at the centroid of the cell ![](https://latex.codecogs.com/gif.latex?i). The
unknown in the above equation ![](https://latex.codecogs.com/gif.latex?%5Cleft%28%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%2C%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%2C%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5Cright%29)
is the gradient at the centroid of cell ![](https://latex.codecogs.com/gif.latex?i). Writing the above equation
for each of the ![](https://latex.codecogs.com/gif.latex?N) neighbors results in the following set of equations.

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Barray%7D%7Bc%7D%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7B1%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7B1%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7B1%7D%3D%5CDelta%20f_%7B1%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7B2%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7B2%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7B2%7D%3D%5CDelta%20f_%7B2%7D%5C%5C%20%5Cvdots%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5CDelta%20x_%7BN%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5CDelta%20y_%7BN%7D&plus;%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5CDelta%20z_%7BN%7D%3D%5CDelta%20f_%7BN%7D%20%5Cend%7Barray%7D)

Writing in the matrix form,
![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20%5CDelta%20x_%7B1%7D%20%26%20%5CDelta%20y_%7B1%7D%20%26%20%5CDelta%20z_%7B1%7D%5C%5C%20%5CDelta%20x_%7B2%7D%20%26%20%5CDelta%20y_%7B2%7D%20%26%20%5CDelta%20z_%7B2%7D%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cvdots%5C%5C%20%5CDelta%20x_%7BN%7D%20%26%20%5CDelta%20y_%7BN%7D%20%26%20%5CDelta%20z_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20A%20%5Cend%7Barray%7D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20df%20%5Cend%7Barray%7D%3D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5CDelta%20f_%7B1%7D%5C%5C%20%5CDelta%20f_%7B2%7D%5C%5C%20%5Cvdots%5C%5C%20%5CDelta%20f_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20%5CDelta%20f%20%5Cend%7Barray%7D)

In this system if we have exactly three non-overlapping neighbors
than we will obtain an unique solution for the three unknowns. If
we have lesser than three neighbors (unlikely) than the system is
under-determined and hence cannot be solved. However, the most common
case is the one where we have more than three neighbors. In such a
case we have an over-determined system and we possibly may have multiple
contradicting solutions. To resolve this problem we resort to a least-square
approximate solution. In the least-square method we try to satisfy
all the equations such that the square of the error in minimized.
For more unknowns we normally resort to numerical methods for calculation
of the least-square solution of the above system, such as the QR method
or the gradient methods. However, for the above system with three
unknowns we can use a symbolic manipulator to obtain a closed form
solution.

This system cannot be solved using direct solvers as the matrix is
not square. First we can generate a normal matrix by pre-multiplying
![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7D),

![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7DA%5C%20df%3DA%5E%7BT%7D%5C%20%5CDelta%20f)

Now the left side matrix is a square matrix which can be inverted
to obtain an least-square solution for ![](https://latex.codecogs.com/gif.latex?df).

![](https://latex.codecogs.com/gif.latex?df%3D%5Cleft%28A%5E%7BT%7DA%5Cright%29%5E%7B-1%7DA%5E%7BT%7D%5C%20%5CDelta%20f)

We can pre-calculate and save ![](https://latex.codecogs.com/gif.latex?%5Cleft%28A%5E%7BT%7DA%5Cright%29%5E%7B-1%7DA%5E%7BT%7D) as
this term is only dependent on the mesh and not on the solution.

We may write the matrix explicitly as,

![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7DA%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bcccc%7D%20%5CDelta%20x_%7B1%7D%20%26%20%5CDelta%20x_%7B2%7D%20%26%20%5Cdots%20%26%20%5CDelta%20x_%7BN%7D%5C%5C%20%5CDelta%20y_%7B1%7D%20%26%20%5CDelta%20y_%7B2%7D%20%26%20%5Cdots%20%26%20%5CDelta%20y_%7BN%7D%5C%5C%20%5CDelta%20z_%7B1%7D%20%26%20%5CDelta%20z_%7B2%7D%20%26%20%5Cdots%20%26%20%5CDelta%20z_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20%5CDelta%20x_%7B1%7D%20%26%20%5CDelta%20y_%7B1%7D%20%26%20%5CDelta%20z_%7B1%7D%5C%5C%20%5CDelta%20x_%7B2%7D%20%26%20%5CDelta%20y_%7B2%7D%20%26%20%5CDelta%20z_%7B2%7D%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cvdots%5C%5C%20%5CDelta%20x_%7BN%7D%20%26%20%5CDelta%20y_%7BN%7D%20%26%20%5CDelta%20z_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D)

![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7DA%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5E%7B2%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20y_%7Bn%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D%5C%5C%20%5C%5C%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20y_%7Bn%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20y_%7Bn%7D%5E%7B2%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20y_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D%5C%5C%20%5C%5C%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20y_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D%20%26%20%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20z_%7Bn%7D%5E%7B2%7D%20%5Cend%7Barray%7D%5Cright%5D)

The inverse will exist if the determinant of the matrix ![](https://latex.codecogs.com/gif.latex?%5Cleft%28A%5E%7BT%7DA%5Cright%29)
is non-zero. This is a problem because, in case of an 1D mesh along
an axis or 2D mesh on a plane, ![](https://latex.codecogs.com/gif.latex?%5CDelta%20x), ![](https://latex.codecogs.com/gif.latex?%5CDelta%20y) or ![](https://latex.codecogs.com/gif.latex?%5CDelta%20z)
will be zero. Therefore one row and one column corresponding to that
direction will be zero, thus resulting in the determinant being equal
to zero. This problem can be solved by first checking if ![](https://latex.codecogs.com/gif.latex?%5CDelta%20x)
for all neighbors is zero, if so then replace all ![](https://latex.codecogs.com/gif.latex?%5CDelta%20x) by ![](https://latex.codecogs.com/gif.latex?C),
similar procedure can be followed for ![](https://latex.codecogs.com/gif.latex?%5CDelta%20y) and ![](https://latex.codecogs.com/gif.latex?%5CDelta%20z).
![](https://latex.codecogs.com/gif.latex?C) is a constant, ![](https://latex.codecogs.com/gif.latex?C%5Csim) neighbor cell distance. This will result
in some arbitrary values of unwanted derivatives (derivatives in the
direction orthogonal to mesh), but correct approximation of the required
derivatives. The neighbor cell distance can be calculated as,

![](https://latex.codecogs.com/gif.latex?C%3D%5Cmin%5Cleft%28%5CDelta%20r_%7Bn%7D%5Cright%29%3B%5Cqquad%5CDelta%20r_%7Bn%7D%3D%5Csqrt%7B%5CDelta%20x_%7Bn%7D%5E%7B2%7D&plus;%5CDelta%20y_%7Bn%7D%5E%7B2%7D&plus;%5CDelta%20z_%7Bn%7D%5E%7B2%7D%7D)

Observing that the matrix is symmetric we can write,

![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7DA%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20a_%7B11%7D%20%26%20a_%7B12%7D%20%26%20a_%7B13%7D%5C%5C%20%5C%5C%20a_%7B12%7D%20%26%20a_%7B22%7D%20%26%20a_%7B23%7D%5C%5C%20%5C%5C%20a_%7B13%7D%20%26%20a_%7B23%7D%20%26%20a_%7B33%7D%20%5Cend%7Barray%7D%5Cright%5D)

where, ![](https://latex.codecogs.com/gif.latex?a_%7B11%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5E%7B2%7D),  ![](https://latex.codecogs.com/gif.latex?a_%7B12%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20y_%7Bn%7D),
![](https://latex.codecogs.com/gif.latex?a_%7B13%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20x_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D),  ![](https://latex.codecogs.com/gif.latex?a_%7B22%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20y_%7Bn%7D%5E%7B2%7D),
![](https://latex.codecogs.com/gif.latex?a_%7B23%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20y_%7Bn%7D%5C%2C%5CDelta%20z_%7Bn%7D) and ![](https://latex.codecogs.com/gif.latex?a_%7B33%7D%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%5CDelta%20z_%7Bn%7D%5E%7B2%7D).
The inverse can be calculated symbolically using Maxima as,

![](https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7BD%7D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccccc%7D%20a_%7B22%7D%5C%2Ca_%7B33%7D-a_%7B23%7D%5E%7B2%7D%20%26%20%26%20a_%7B13%7D%5C%2Ca_%7B23%7D-a_%7B12%7D%5C%2Ca_%7B33%7D%20%26%20%26%20a_%7B12%7D%5C%2Ca_%7B23%7D-a_%7B13%7D%5C%2Ca_%7B22%7D%5C%5C%20%5C%5C%20a_%7B13%7D%5C%2Ca_%7B23%7D-a_%7B12%7D%5C%2Ca_%7B33%7D%20%26%20%26%20a_%7B11%7D%5C%2Ca_%7B33%7D-a_%7B13%7D%5E%7B2%7D%20%26%20%26%20a_%7B12%7D%5C%2Ca_%7B13%7D-a_%7B11%7D%5C%2Ca_%7B23%7D%5C%5C%20%5C%5C%20a_%7B12%7D%5C%2Ca_%7B23%7D-a_%7B13%7D%5C%2Ca_%7B22%7D%20%26%20%26%20a_%7B12%7D%5C%2Ca_%7B13%7D-a_%7B11%7D%5C%2Ca_%7B23%7D%20%26%20%26%20a_%7B11%7D%5C%2Ca_%7B22%7D-a_%7B12%7D%5E%7B2%7D%20%5Cend%7Barray%7D%5Cright%5D)

where ![](https://latex.codecogs.com/gif.latex?D) is the determinant of the matrix ![](https://latex.codecogs.com/gif.latex?A%5E%7BT%7DA),

![](https://latex.codecogs.com/gif.latex?D%3Da_%7B11%7D%5Cleft%28a_%7B22%7D%5C%2Ca_%7B33%7D-a_%7B23%7D%5E%7B2%7D%5Cright%29-a_%7B12%7D%5Cleft%28a_%7B12%7D%5C%2Ca_%7B33%7D-a_%7B13%7D%5C%2Ca_%7B23%7D%5Cright%29&plus;a_%7B13%7D%5Cleft%28a_%7B12%7D%5C%2Ca_%7B23%7D-a_%7B13%7D%5C%2Ca_%7B22%7D%5Cright%29)

The influence of the further away cells can be reduced by using weights
based on inverse of distance. The weighted system can be defined by
modifying ![](https://latex.codecogs.com/gif.latex?A) and ![](https://latex.codecogs.com/gif.latex?%5CDelta%20f) as,

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bcccc%7D%20w_%7B1%7D%20%26%200%20%26%20%5Cdots%20%26%200%5C%5C%200%20%26%20w_%7B2%7D%20%26%20%5Cdots%20%26%200%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cddots%20%26%20%5Cvdots%5C%5C%200%20%26%200%20%26%20%5Cdots%20%26%20w_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20%5CDelta%20x_%7B1%7D%20%26%20%5CDelta%20y_%7B1%7D%20%26%20%5CDelta%20z_%7B1%7D%5C%5C%20%5CDelta%20x_%7B2%7D%20%26%20%5CDelta%20y_%7B2%7D%20%26%20%5CDelta%20z_%7B2%7D%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cvdots%5C%5C%20%5CDelta%20x_%7BN%7D%20%26%20%5CDelta%20y_%7BN%7D%20%26%20%5CDelta%20z_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20A%20%5Cend%7Barray%7D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20df%20%5Cend%7Barray%7D%3D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bcccc%7D%20w_%7B1%7D%20%26%200%20%26%20%5Cdots%20%26%200%5C%5C%200%20%26%20w_%7B2%7D%20%26%20%5Cdots%20%26%200%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cddots%20%26%20%5Cvdots%5C%5C%200%20%26%200%20%26%20%5Cdots%20%26%20w_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5CDelta%20f_%7B1%7D%5C%5C%20%5CDelta%20f_%7B2%7D%5C%5C%20%5Cvdots%5C%5C%20%5CDelta%20f_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20%5CDelta%20f%20%5Cend%7Barray%7D)

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20w_%7B1%7D%5C%2C%5CDelta%20x_%7B1%7D%20%26%20w_%7B1%7D%5C%2C%5CDelta%20y_%7B1%7D%20%26%20w_%7B1%7D%5C%2C%5CDelta%20z_%7B1%7D%5C%5C%20w_%7B2%7D%5C%2C%5CDelta%20x_%7B2%7D%20%26%20w_%7B2%7D%5C%2C%5CDelta%20y_%7B2%7D%20%26%20w_%7B2%7D%5C%2C%5CDelta%20z_%7B2%7D%5C%5C%20%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cvdots%5C%5C%20w_%7BN%7D%5C%2C%5CDelta%20x_%7BN%7D%20%26%20w_%7BN%7D%5C%2C%5CDelta%20y_%7BN%7D%20%26%20w_%7BN%7D%5C%2C%5CDelta%20z_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20A%20%5Cend%7Barray%7D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%5C%5C%20%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20df%20%5Cend%7Barray%7D%3D%5Cbegin%7Barray%7D%7Bc%7D%20%5Cunderbrace%7B%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20w_%7B1%7D%5C%2C%5CDelta%20f_%7B1%7D%5C%5C%20w_%7B2%7D%5C%2C%5CDelta%20f_%7B2%7D%5C%5C%20%5Cvdots%5C%5C%20w_%7BN%7D%5C%2C%5CDelta%20f_%7BN%7D%20%5Cend%7Barray%7D%5Cright%5D%7D%5C%5C%20%5CDelta%20f%20%5Cend%7Barray%7D)

The weights may be chosen based on inverse distance as,

![](https://latex.codecogs.com/gif.latex?w_%7Bn%7D%3D%5Cfrac%7B1%7D%7B%5CDelta%20r_%7Bn%7D%7D%5C%20.)

The rest of the formulation remains the same as above.

### Green-Gauss method for calculation of solution gradient
Another popular method for calculation of gradients is the Green-Gauss
method. In this method the Gauss divergence theorem is used to obtain
an average gradient in the given region (cell in our case). We are
interested in calculation of gradient at the centroid, which is equal
to the average value of the gradient in the cell (assuming linear
distribution) as per the definition of centroid.

![](https://latex.codecogs.com/gif.latex?%5Cleft.%5Cnabla%20f%5Cright%7C_%7Bi%7D%3D%5Cleft%28%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%5Cright%7C_%7Bi%7D%2C%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%5Cright%7C_%7Bi%7D%2C%5Cleft.%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%5Cright%7C_%7Bi%7D%5Cright%29%3D%5Cleft%28%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%2C%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%7D%2C%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%7D%5Cright%29%5C%20.)

Let us start with calculation of derivative with respect to ![](https://latex.codecogs.com/gif.latex?x),

![](https://latex.codecogs.com/gif.latex?%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Ciiint_%7BV%7D%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7DdV%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Ciiint_%7BV%7D%5Cnabla%5Ccdot%5Cleft%28f%2C0%2C0%5Cright%29dV)


![](https://latex.codecogs.com/gif.latex?%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Ciint_%7BA%7D%5Cleft%28f%2C0%2C0%5Cright%29%5Ccdot%5Chat%7Bn%7D%5C%2CdA)

where, ![](https://latex.codecogs.com/gif.latex?%5Chat%7Bn%7D%3D%5Cleft%28n_%7Bx%7D%2Cn_%7By%7D%2Cn_%7Bz%7D%5Cright%29) is a unit normal
at the faces of the cell. Using the dot product, therefore we get,

![](https://latex.codecogs.com/gif.latex?%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Ciint_%7BA%7Df%5C%2Cn_%7Bx%7DdA%5C%20.)

Since ![](https://latex.codecogs.com/gif.latex?n_%7Bx%7D) is constant for a given face we can carryout a discrete
integration over ![](https://latex.codecogs.com/gif.latex?N_%7Bf%7D) faces,

![](https://latex.codecogs.com/gif.latex?%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Csum_%7Bn%3D1%7D%5E%7BN_%7Bf%7D%7Dn_%7Bxn%7D%5Ciint_%7BA_%7Bn%7D%7Df%5C%2CdA%5C%20.)


![](https://latex.codecogs.com/gif.latex?%5Cboxed%7B%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20x%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Csum_%7Bn%3D1%7D%5E%7BN_%7Bf%7D%7D%5Ctext%7BArea%7D_%7Bn%7D%5C%20n_%7Bxn%7D%5Cbar%7Bf%7D_%7Bn%7D%7D%5C%20%3B%5Cqquad%5Cqquad%5Cbar%7Bf%7D_%7Bn%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7BArea%7D_%7Bn%7D%7D%5Ciint_%7BA_%7Bn%7D%7Df%5C%2CdA%5C%20%2C)

where, ![](https://latex.codecogs.com/gif.latex?n_%7Bxn%7D) is the x-component of unit-normal of the ![](https://latex.codecogs.com/gif.latex?n%5E%7B%5Ctext%7Bth%7D%7D)
face, ![](https://latex.codecogs.com/gif.latex?%5Cbar%7Bf%7D_%7Bn%7D) is the average value of ![](https://latex.codecogs.com/gif.latex?f) over face ![](https://latex.codecogs.com/gif.latex?n).
Similarly,

![](https://latex.codecogs.com/gif.latex?%5Cboxed%7B%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20y%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Csum_%7Bn%3D1%7D%5E%7BN_%7Bf%7D%7D%5Ctext%7BArea%7D_%7Bn%7D%5C%20n_%7Byn%7D%5Cbar%7Bf%7D_%7Bn%7D%7D)

and

![](https://latex.codecogs.com/gif.latex?%5Cboxed%7B%5Coverline%7B%5Cfrac%7B%5Cpartial%20f%7D%7B%5Cpartial%20z%7D%7D%3D%5Cfrac%7B1%7D%7B%5Ctext%7Bvolume%7D%7D%5Csum_%7Bn%3D1%7D%5E%7BN_%7Bf%7D%7D%5Ctext%7BArea%7D_%7Bn%7D%5C%20n_%7Bzn%7D%5Cbar%7Bf%7D_%7Bn%7D%7D%5C%20.)


Assuming a linear distribution of ![](https://latex.codecogs.com/gif.latex?f) over the face, the average
for the face will be equal to the value at the centroid. The ![](https://latex.codecogs.com/gif.latex?%5Cbar%7Bf%7D)
therefore can be calculated by estimating the value of ![](https://latex.codecogs.com/gif.latex?f) at the
centroid. The value at the face nodes can be first approximated and
then the value at the centroid can be estimated by weighing the node
values based on the distance of node from the face centroid.

Consider a node with ![](https://latex.codecogs.com/gif.latex?N_%7Bc%7D) number of surrounding cells. The value
of ![](https://latex.codecogs.com/gif.latex?f) at such a node can be approximated by using distance weighted
average as,

![](https://latex.codecogs.com/gif.latex?f%3D%5Csum_%7Bn%3D1%7D%5E%7BN_%7Bc%7D%7Dw_%7Bn%7Df_%7Bn%7D)

where ![](https://latex.codecogs.com/gif.latex?w_%7Bn%7D%3D%5Chat%7Bw%7D_%7Bn%7D/%5Csum_%7Bm%3D1%7D%5E%7BN_%7Bc%7D%7D%5Chat%7Bw%7D_%7Bm%7D), ![](https://latex.codecogs.com/gif.latex?%5Chat%7Bw%7D_%7Bn%7D%3D1/%5CDelta%20r_%7Bn%7D),
![](https://latex.codecogs.com/gif.latex?%5CDelta%20r_%7Bn%7D%3D%5Csqrt%7B%5CDelta%20x_%7Bn%7D%5E%7B2%7D&plus;%5CDelta%20y_%7Bn%7D%5E%7B2%7D&plus;%5CDelta%20z_%7Bn%7D%5E%7B2%7D%7D)
is the distance between the node and the centroid of the ![](https://latex.codecogs.com/gif.latex?n%5E%7B%5Ctext%7Bth%7D%7D)
neighbor. ![](https://latex.codecogs.com/gif.latex?f_%7Bn%7D) is the function value at the centroid of the neighbor
cell. After calculation of the node values of a face, the face centroid
value can be approximated by distance weighted average of node values
of the face.
