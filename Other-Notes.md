I have been researching several aspects of writing an nD version of regularizeData3d.

1. Implementing general linear interpolation on unevenly spaced grid. Implementing the linear linterpolation (bilinear, trilinear, quadlinear, quintilinear, etc.) is straight forward.  

    number of points needed for linear nD interpolation: 2^n (2 points in each dimension)
    * 1d – 2 points
    * 2d – 4 points
    * 3d – 8 points
    * 4d – 16 points
    * 5d – 32 points
    * etc

3. Implementing cubic interpolation on even or uneven spaced grid. General cubic interpolation seems like Lagrange Shape functions in the Finite Element Method (my reference is the Schaum’s Outline for Finite Element Analysis, pages 173, 177, 228, 233). I am hoping that the Lagrangian polynomial approach will be good enough for regularizeNd because of how easy deal with the shape functions are.

    number of points needed for cubic nD interpolation: 4^n (4 points in each dimension)
    * 1d – 4 points
    * 2d – 16 points
    * 3d – 64 points
    * 4d – 256 points
    * 5d – 1024 points
    * etc