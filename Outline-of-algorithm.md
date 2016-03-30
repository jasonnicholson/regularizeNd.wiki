Given: A scattered set of n-dimensional data. There is n inputs and 1 output for each point. There are a total of m points. The output grid is defined such that the scattered n-d data is totally contained within the grid and is of size p x q.

Find: the values at the output grid locations such that there is a balance of goodness of fit and smoothness.

1. Number the output grid points. This number will correspond to the column of the A_fidelity matrix.
2. Assume the scattered data is numbered already. The number corresponds to the row in A_fidelity matrix.
2. Determine the adjacency of scattered data within the output grid.
3. Find the weights and indexes of the scattered points for the given interpolation function.
4. Assemble the weights in the A_fidelity matrix.
5. Compute the 2nd derivative in each dimensions.
6. Compute the weighting of the 2nd derivative matrix,  S. 
7. Use the backslash operator to solve. 

Notes, check into if Cuthill-McKee is necessary with the backslash operator.

Benchmark SuiteSparse vs. the backslash operator for the least squares problem. Use a large rectangular matrix from [http://www.cise.ufl.edu/research/sparse/matrices/](here) as a starting benchmark. Compare amd, metis, etc, for matrix reordering.

Consider using SuiteSparse as an alternative if it is significantly faster than the backslash operator.
