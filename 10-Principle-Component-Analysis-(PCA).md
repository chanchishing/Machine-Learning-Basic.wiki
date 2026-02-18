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
# Proof: Deriving the Covariance Matrix from $X^TX$

This proof demonstrates why the sample covariance matrix for a **mean-centered** dataset $X$ is calculated as $\frac{1}{n-1}X^TX$.

### 1. Definitions and Setup

Let $X$ be a data matrix with dimensions $n \times p$:
*   $n$: Number of samples (rows).
*   $p$: Number of features (columns).
*   $x_{ij}$: The value of the $j$-th feature for the $i$-th sample.

$$
X = \begin{bmatrix}
x_{11} & x_{12} & \dots & x_{1p} \\
x_{21} & x_{22} & \dots & x_{2p} \\
\vdots & \vdots & \ddots & \vdots \\
x_{n1} & x_{n2} & \dots & x_{np}
\end{bmatrix}
$$

**Assumption:** The data is **Centered**.
This means the mean of every column is 0 ($\bar{x}_j = 0$ for all $j$).

---

### 2. The Statistical Definition of Covariance

The sample covariance between any two feature vectors (columns) $j$ and $k$ is defined as:

$$ q_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k) $$

Since the data is **centered**, we know that $\bar{x}_j = 0$ and $\bar{x}_k = 0$. The formula simplifies to:

$$ q_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} \cdot x_{ik}) $$

**Key Insight:** The term $\sum_{i=1}^{n} x_{ij} x_{ik}$ is simply the **Dot Product** of column $j$ and column $k$.

---

### 3. The Matrix Multiplication Approach ($X^TX$)

Now, let's look at the linear algebra operation $X^TX$.

**The Transpose ($X^T$):**
The rows of $X^T$ are the columns of $X$. Let's denote the $j$-th column of $X$ as a vector $\mathbf{c}_j$.

$$
X = \begin{bmatrix} | & | & & | \\ \mathbf{c}_1 & \mathbf{c}_2 & \dots & \mathbf{c}_p \\ | & | & & | \end{bmatrix}
\quad \implies \quad
X^T = \begin{bmatrix} - \mathbf{c}_1^T - \\ - \mathbf{c}_2^T - \\ \vdots \\ - \mathbf{c}_p^T - \end{bmatrix}
$$

**The Product ($X^TX$):**
When we multiply row $j$ of $X^T$ by column $k$ of $X$, we calculate the element at position $(j, k)$ in the resulting matrix.

$$ (X^TX)_{jk} = (\text{Row } j \text{ of } X^T) \cdot (\text{Column } k \text{ of } X) $$
$$ (X^TX)_{jk} = \mathbf{c}_j^T \cdot \mathbf{c}_k $$

Written as a summation, the dot product of two column vectors of length $n$ is:

$$ (X^TX)_{jk} = \sum_{i=1}^{n} x_{ij} x_{ik} $$

---

### 4. Conclusion

Compare the results from Step 2 and Step 3.

1.  **From Statistics:** The numerator of the covariance is $\sum_{i=1}^{n} x_{ij} x_{ik}$.
2.  **From Linear Algebra:** The element $(j,k)$ of matrix $X^TX$ is $\sum_{i=1}^{n} x_{ij} x_{ik}$.

Therefore, to get the full covariance matrix ($Q$), we simply multiply the matrix $X^TX$ by the scaling factor $\frac{1}{n-1}$:

$$ Q = \frac{1}{n-1} X^T X $$

This matrix $Q$ is now the Covariance Matrix, where:
*   The diagonal elements $(j,j)$ are the **Variances** of feature $j$.
*   The off-diagonal elements $(j,k)$ are the **Covariances** between feature $j$ and feature $k$.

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



