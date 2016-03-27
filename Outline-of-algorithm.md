Given: A scattered set of n-dimensional data. There is n inputs and 1 output for each point. There are a total of m points. The output grid is defined such that the scattered n-d data is totally contained within the grid.

Find: the values at the output grid locations such that there is a balance of goodness of fit and smoothness.

1. Number the output grid points. This number will correspond to the column of the A_fidelity matrix.
2. Assume the scattered data is numbered already. The number corresponds to the row in A_fidelity matrix.
2. Determine the adjacency of scattered data within the output grid.
3. Find the weights and indexes of the scattered points for the given interpolation function.
4. 