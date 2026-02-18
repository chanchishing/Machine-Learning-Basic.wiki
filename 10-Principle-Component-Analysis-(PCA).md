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


If you have two vectors of data $a$ and $b$ (representing two features like "Height" and "Weight"), the statistical formula for their covariance is:

$$ \text{Cov}(a, b) = \frac{\sum_{i=1}^{n} (a_i - \bar{a})(b_i - \bar{b})}{n - 1} $$

If the data is centered, then the means $\bar{a}$ and $\bar{b}$ are 0. The formula simplifies to:

$$ \text{Cov}(a, b) = \frac{\sum_{i=1}^{n} a_i b_i}{n - 1} $$

The numerator (
∑
a
i
b
i
∑a 
i
​
 b 
i
​
 ) is simply the Dot Product of vector 
a
a and vector 
b
b.



***

# Proof: Connection between SVD and Covariance Matrix

This derivation demonstrates the mathematical link between **Singular Value Decomposition (SVD)** and **Principal Component Analysis (PCA)**. Specifically, it proves why the Singular Values ($\sigma$) are related to the Eigenvalues/Variances ($\lambda$).

### Assumptions and Definitions

1.  Let $X$ be an $n \times p$ data matrix ($n$ samples, $p$ features).
2.  **Crucial:** $X$ is **mean-centered** (the mean of every column is 0).
3.  **Covariance Matrix ($C$):**
    $$ C = \frac{1}{n-1} X^T X $$
4.  **SVD of $X$:**
    $$ X = U \Sigma V^T $$
    *   $U$: $n \times n$ (Orthogonal)
    *   $\Sigma$: $n \times p$ (Diagonal matrix of Singular Values $\sigma$)
    *   $V^T$: $p \times p$ (Orthogonal)

---

### The Step-by-Step Proof

**Step 1: Substitute SVD into the Covariance Formula**
Replace $X$ with its SVD components ($U \Sigma V^T$):

$$ C = \frac{1}{n-1} (U \Sigma V^T)^T (U \Sigma V^T) $$

**Step 2: Apply the Transpose Property**
Recall the linear algebra rule for transposing products: $(ABC)^T = C^T B^T A^T$.

$$ C = \frac{1}{n-1} (V \Sigma^T U^T) (U \Sigma V^T) $$

**Step 3: Group the terms**
We can group the inner matrices. Notice that $U$ and $U^T$ are next to each other.

$$ C = \frac{1}{n-1} V \Sigma^T \underbrace{(U^T U)}_{=I} \Sigma V^T $$

**Step 4: Simplify using Orthogonality**
Since $U$ is an orthogonal matrix, $U^T U = I$ (Identity Matrix). The identity matrix vanishes in multiplication.

$$ C = \frac{1}{n-1} V (\Sigma^T \Sigma) V^T $$

**Step 5: Rearrange to match Eigendecomposition**
We can move the scalar $\frac{1}{n-1}$ inside the parentheses associated with $\Sigma$.

$$ C = V \left( \frac{\Sigma^T \Sigma}{n-1} \right) V^T $$

---

### Comparison and Conclusion

The standard **Spectral Decomposition (Eigendecomposition)** of a covariance matrix is defined as:

$$ C = Q \Lambda Q^T $$

*   $Q$: Matrix of Eigenvectors
*   $\Lambda$: Diagonal matrix of Eigenvalues ($\lambda$)

By comparing our derived equation ($C = V \left( \frac{\Sigma^T \Sigma}{n-1} \right) V^T$) with the standard definition ($C = Q \Lambda Q^T$), we can conclude two things:

1.  ** The Eigenvectors ($Q$) are the Right Singular Vectors ($V$).**
2.  **The Eigenvalues ($\Lambda$) are related to the Singular Values ($\Sigma$) by the following formula:**

$$ \Lambda = \frac{\Sigma^2}{n-1} $$

Or, for each individual component $i$:

$$ \lambda_i = \frac{\sigma_i^2}{n-1} $$

**Interpretation:**
The Variance ($\lambda$) is the average of the squared Singular Values ($\sigma^2$) (Sums of Squares).