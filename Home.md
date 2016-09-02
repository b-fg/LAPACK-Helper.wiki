# Welcome to the LAPACK Helper wiki!

The LAPACK Helper module allows FORTRAN users to use the LAPACK library in a more compact way.
The LAPACK subroutines have been simplified in higher-level procedures to simplify its usage.

At the moment the following operations are included:

* `inv(A)` - Function returning the inverse of a general squared matrix.

* `dot(A,B)` - Function returning the matrix multiplication of A·B.

* `svd(A,U,S,Sdiag,Vt)` - Subroutine returning the matrices which belong to the SVD truncated decomposition of a general matrix A(mxn).

For n<=m: `A(mxn) = U(mxm) * S(mxn) * Vt(nxn) = Un(mxn) * Sn(nxn) * Vt(nxn)`

For n>=m: `A(mxn) = U(mxm) * S(mxn) * Vt(nxn) =  U(mxm) * Sn(mxm) * Vtm(mxn)`

* `eigenvalues(A,WR,WI,VR)` - Subroutine returning the eigenvalues of a general squared matrix A(nxn) in an array form and right eigenvectors in a matrix form: Eigenvalues real part WR(n), eigenvalues real part WI(n), Right eigenvectors VR(n,n).

* `print_eigenvalues(desc,WR,WI)` - Subroutine to print the eigenvalues where `desc` is the printing title.

* `print_eigenvectors(desc,WI,V)` - Subroutine to print the eigenvectors V(nxn).
 

Procedures within the module might have been written by other authors. Find the list below:

* `inv` - http://fortranwiki.org/fortran/show/Matrix+inversion

* `SVD_truncated_U, SVD_truncated_V` - https://people.sc.fsu.edu/~jburkardt/f_src/svd_truncated/svd_truncated.html

* `SVD_truncated_V` - https://people.sc.fsu.edu/~jburkardt/f_src/svd_truncated/svd_truncated.html

* `print_eigenvalues, print_eigenvectors` https://software.intel.com/sites/products/documentation/doclib/mkl_sa/11/mkl_lapack_examples/sgeev_ex.f.htm





