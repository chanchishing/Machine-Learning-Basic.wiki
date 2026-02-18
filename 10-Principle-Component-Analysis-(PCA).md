## Singular Value Decomposition and PCA

PCA make use of Singular Value Decomposition (SVD) to preserve information in a data set by transforming data along the major "Principal Axes"  so as reduce the no. of features.

SVD is a method for breaking a matrix down into three simpler, specific matrices. It allows us to simplify complex data, remove noise, and uncover the underlying patterns in a dataset.

For a matrix $X$ (which represents your data), SVD states that you can factorize it into the product of three specific matrices:

$$X=U\Sigma V^T$$
 
Where:

$X$: The original matrix (dimensions n × p). $X$ does not need to be square. It can be rectangular.

$U$: The Left Singular Vectors (n × n). This is an orthogonal matrix.

$\Sigma$: The Singular Values (n x p).  This is a diagonal matrix. The numbers on the diagonal are non-negative and are sorted in descending order. These numbers represent the "strength" or "importance" of the patterns found.

$V^T$: The Right Singular Vectors (p × p).  This is the transpose of an orthogonal matrix.

To understand SVD intuitively, SVD as a machine that transforms a vector in space (moves it, stretches it, rotates it).  SVD tells us that any linear transformation, no matter how complex, can be broken down into three simple steps:

- Rotate: The matrix $V^T$ rotates (or reflects) the vector to align it with the axes.

- Stretch: The matrix $\Sigma$ stretches (or shrinks) the vector along those axes. The amount of stretching is determined by the singular values.

- Rotate again: The matrix $U$ rotates the vector again to its final position.

### The Power of "Truncated SVD"

Because the singular values in $\Sigma$ are sorted from largest to smallest, the first few values contain the most information about the matrix. The small values at the bottom usually represent noise.
 
We can keep the top $k$ singular values and throw away the rest. This creates a "low-rank approximation" of the original matrix.

Result: We have a smaller matrix (n x k) where k<p that requires less memory but still retains 95-99% of the important structure of the original data.

### PCA 

PCA's Goal: Keep the directions with the highest Variance and throw away the rest (In general, data with higher variance is embedding more information).

Truncated SVD's Goal: Keep the components with the largest Singular Values and throw away the rest.

Mathematically, they are the same thing because:

$$ \text{Variance} \propto (\text{Singular Value})^2 $$

(Specifically, Variance 
λ
=
σ
2
n
−
1
λ= 
n−1
σ 
2
 
​
 ).

So, selecting the top $k$ singular values (SVD) is mathematically identical to selecting the top $k$ variance components (PCA).


