### Division 

Most BLAS routines like GEMM, GEMV, GER only perform multiplication and add. As long as there is no overflow (e.g. very big number), the GPU always achieve bit-wise consistence with the CPU results. However, the TRSM and TRTRI routine perform division. Therefore, there are some precision differences between Netlib CBLAS (which we compare to) and rocBLAS. 

For example, the gtest may falsely report such failure by using gtest macro ASSERT_FLOAT_EQ in STRSM: 

` Expected: hCPU[i+j*lda] Which is: -0.66039091`

`To be equal to: hGPU[i+j*lda]`
      `Which is: -0.66039127`
 
However, since we achieve 5 digits consistency (0.66039), we think rocBLAS result is correct. Therefore, we use 
gtest ASSERT_NEAR in TRSM to replace ASSERT_FLOAT_EQ which is used for other routines.

### Well-conditioned Matrix

Generally, TRTRI and TRSM has matrix inversion involved (accessing half of the matrix). Matrix inversion generally is not numerical stable operation, especially when the matrix is [ill-conditioned] (https://en.wikipedia.org/wiki/Condition_number).
A random matrix is very ill-conditioned typically. Such matrix will cause serious overflow. 

In order to generate a well-conditioned matrix, we perform an LU factorization first on this random matrix. 
The factorized Lower and upper part overwrite the original matrix. The factorized matrix is a well-conditioned matrix and used as the input matrix in rocBLAS TRSM test.  



 

   
