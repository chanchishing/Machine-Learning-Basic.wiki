## Singular Value Decomposition

PCA make use of Singular Value Decomposition (SVD) to preserve information in a data set by transforming data along the major "Principal Axes"  so as reduce the no. of features.

SVD is a method for breaking a matrix down into three simpler, specific matrices. It allows us to simplify complex data, remove noise, and uncover the underlying patterns in a dataset.

For a matrix $X$ (which represents your data), SVD states that you can factorize it into the product of three specific matrices:

$$X=U\Sigma V^T$$
 
Where:

$X$: The original matrix (dimensions n × p). $X$ does not need to be square. It can be rectangular.

$U$: The Left Singular Vectors (n × n). This is an orthogonal matrix.

$\Sigma$: The Singular Values (n x p).  This is a diagonal matrix. The numbers on the diagonal are non-negative and are sorted in descending order. These numbers represent the "strength" or "importance" of the patterns found.

$V^T$: The Right Singular Vectors (p × p).  This is the transpose of an orthogonal matrix.