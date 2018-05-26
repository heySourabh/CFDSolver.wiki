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