I am putting the code for regularizeNd here:
https://github.com/jasonnicholson/regularizeNd/

My outline of the algorithm is here:
https://github.com/jasonnicholson/regularizeNd/wiki/Outline-of-algorithm

I have been researching several aspects of writing an nD version of regularizeData3d.

1. Reordering of the sparse matrix. I have found that the MATLAB backslash operator uses the SuiteSparseQR solver for the least squares problem, min(||Ax-b||). The SuiteSparseQR solver uses COLAMD for reordering which you can find out by examining the spparms.m function code. spparms.m says:

% Solving rectangular matrices within \ and /:
% The SuiteSparseQR QR-based solver uses COLAMD.

There is another option for reordering in using AMD. See the spparms.m and spparms(‘autoamd’).

In my research of SuiteSparse, the SuiteSparseQR with column reordering via colamd is pretty optimal and very good even for large matrices. You can see this by running the SuiteSparseQR test suite via Tim Davis’s website: http://faculty.cse.tamu.edu/davis/suitesparse.html . Also, watch his youtube video on SuiteSparse and at 34 minutes he talks about SuiteSparseQR and performance with different reordering algorithms (note this was recorded in 2013): https://www.youtube.com/watch?v=7ph4ZQ9oEIc

So basically, I think I have my solver chosen.

2. Implementing general linear interpolation on unevenly spaced grid. Implementing the linear linterpolation (bilinear, trilinear, quadlinear, quintilinear, etc.) is straight forward. The biggest problem I have run into is locating the cell that the scattered points are located in on an unevenly spaced grid. I haven’t looked closely at RegularizeData3d yet to figure out how you are doing this; I will soon. I assume that a combination of linear search and binary search is probably the best bet. I have to be careful to vectorize the search for speed purposes. Also, for now I have opted to write a evenly spaced (in each dimension) version of regularizeNd; this should be easier to implement than the irregular spaced grid because the cell index can be directly calculated. Once I have written the evenly spaced version and debugged it, I will move on to uneven spacing.

number of points needed for linear nD interpolation: 2^n (2 points in each dimension)
1d – 2 points
2d – 4 points
3d – 8 points
4d – 16 points
5d – 32 points
etc

3. Implementing cubic interpolation on even or uneven spaced grid. General cubic interpolation seems like Lagrange Shape functions in the Finite Element Method (my reference is the Schaum’s Outline for Finite Element Analysis, pages 173, 177, 228, 233). However, I find no documentation comparing Lagrange polynomials to tricubic or bicubic interpolation via google. I don’t see why this comparison has not been made. The Lagrange polynomials for an even spaced grid is where I am going to start. In my research I found a lot of talk about how Lagrangian polynomials can be unstable in that perturbations of the nodal values can cause large changes in the shape of the interpolation functions for high degree Lagrange polynomials. I am hoping that the Lagrangian polynomial approach will be good enough for regularizeNd because of how easy deal with the shape functions are. If you drop me an email, I can send you pictures and more explanation from my resources (mainly Schaum’s Outline).

MATLAB uses the cubic convolution in its griddedInterpolant function. I don’t know what the cubic convolution is even though I have found that bicubic wiki page has a short explanation of the cubic convolution. This might be a better approach but I am unfamiliar with this.

number of points needed for cubic nD interpolation: 4^n (4 points in each dimension)
1d – 4 points
2d – 16 points
3d – 64 points
4d – 256 points
5d – 1024 points
etc