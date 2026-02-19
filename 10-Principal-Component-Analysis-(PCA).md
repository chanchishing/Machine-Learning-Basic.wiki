## Singular Value Decomposition and PCA

PCA makes use of Singular Value Decomposition (SVD) to preserve information in a data set by transforming data along the major "Principal Axes"  so as reduce the no. of features.

SVD is a method for breaking a matrix down into three simpler, specific matrices. It allows us to simplify complex data, remove noise, and uncover the underlying patterns in a dataset.

For a matrix $X$ (which represents your data), SVD states that you can factorize it into the product of three specific matrices:

$$X=U\Sigma V^T$$
 
Where:

$X$: The original matrix (dimensions n × p). $X$ does not need to be square. It can be rectangular.

$U$: The Left Singular Vectors (n × n). This is an **Orthogonal** matrix (meaning its columns are **orthonormal** vectors with unit length).

$\Sigma$: The Singular Values (n x p).  This is a diagonal matrix. The numbers on the diagonal are non-negative and are sorted in descending order. These numbers represent the "strength" or "importance" of the patterns found.

$V^T$: The Right Singular Vectors (p × p).  This is the transpose of an **Orthogonal** matrix (meaning its rows are **orthonormal** vectors with unit length).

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

PCA relies on the property of SVD applied on **mean centered** input matrix.  Therefore, the input dataset **MUST** be pre-processed to center to the mean before running SVD (unless calling a library that will do the preprocessing under the hood).  

#### - Covariance Matrix is related to the term $X^TX$ (for a mean centered $X$)

The below shows that for a **mean-centered** dataset $X$, the sample covariance matrix is $\frac{1}{n-1}X^TX$.  

For an element $x_{ij}$ in $X$, it represent the value of the $j$-th feature (column) for the $i$-th sample (row).

Since the data is **Centered**, which means the mean of every column is 0 ($\bar{x}_j = 0$ for all $j$).

$$
X = \begin{bmatrix}
x_{11} & x_{12} & \dots & x_{1p} \\
x_{21} & x_{22} & \dots & x_{2p} \\
\vdots & \vdots & \ddots & \vdots \\
x_{n1} & x_{n2} & \dots & x_{np}
\end{bmatrix}
$$


By definition of Sample Covariance, the sample covariance between any two feature vectors (columns) $j$ and $k$ is:

$$ c_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k) $$

Since the data is **centered**, we know that $\bar{x}_j = 0$ and $\bar{x}_k = 0$. The formula simplifies to:

$$ c_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} \cdot x_{ik}) \cdot\cdot\cdot\cdot\cdot\cdot \\{1\\}$$

Also note the term $\sum_{i=1}^{n} x_{ij} x_{ik}$ is actually the **Dot Product** of column $j$ and column $k$.

We can break down the multiplication of $X^TX$ as we multiply row $j$ of $X^T$ by column $k$ of $X$ and sum them up.  The dot product of $j$-th and $k$-th column vector of length $n$ is:

$$ (X^TX)_{jk} = \sum_{i=1}^{n} x_{ij} x_{ik} \cdot\cdot\cdot\cdot\cdot\cdot \\{2\\}$$

To get the full covariance matrix ($C$), we combine{1} and {2} by multiply the matrix $X^TX$ by the scaling factor $\frac{1}{n-1}$:

$$ C = \frac{1}{n-1} X^T X $$

This matrix $C$ is now the Covariance Matrix of the **mean centered** matrix $X$, where:
- The diagonal elements $(j,j)$ are the **Variances** of feature $j$.
- The off-diagonal elements $(j,k)$ are the **Covariances** between feature $j$ and feature $k$.


#### - Connecting PCA and SVD

Having learn $X^TX$ is the covariance matrix of a mean-centered matrix $X$. We can now connect the concept of PCA and SVD. Let $X$ be a mean-centered matrix and we apply SVD on it.

$$
\begin{alignat*}{4}
&& X &= U\Sigma V^T && \\
&& X^TX &= (U\Sigma V^T)^TU\Sigma V^T && \text{multiple both side by $X^T$ and substitue defnition of $X$}\\
&& X^TX &= V \Sigma^T U^T U\Sigma V^T && \\
&& X^TX &= V \Sigma^T \Sigma V^T && U^TU=I~\because U \text{ is orthogonal}\\
&& \dfrac{1}{n-1}X^TX &= V \dfrac{\Sigma^T \Sigma}{n-1} V^T &&\text{multiply scalar $\dfrac{1}{n-1}$ to both side}\\
&& C&= V \left(\dfrac{\Sigma^T \Sigma}{n-1}\right) V^T &&\\
\end{alignat*}
$$

The standard **Spectral Decomposition (Eigendecomposition)** of a covariance matrix (which is a Symmetric Matix)is defined as:

$$ C = Q \Lambda Q^T $$

*   $Q$: Matrix of Eigenvectors
*   $\Lambda$: Diagonal matrix of Eigenvalues ($\lambda$)

By comparing our derived equation ($C = V \left( \frac{\Sigma^T \Sigma}{n-1} \right) V^T$) with the standard definition ($C = Q \Lambda Q^T$), we can conclude two things:

1.  The Eigenvectors ($Q$) are the Right Singular Vectors ($V$).
2.  The Eigenvalues ($\Lambda$) are related to the Singular Values ($\Sigma$) by the following formula:

$$ \Lambda = \frac{\Sigma^T \Sigma}{n-1} $$

Or, for each individual component $i$:

$$ \lambda_i = \frac{\sigma_i^2}{n-1}~~~~\text{  $\because \Sigma$ is a diagonal Matrix of Singular Values} $$

The Variance ($\lambda$) is the average of the squared Singular Values ($\sigma^2$) (Sums of Squares).

### Interpreting PCA Result

We can get further insight from the SVD decomposition result of $X$ in PCA.

$$X=U\Sigma V^T$$

**Loadings ($V$)**: For each row of $V$ (which is with p-elements), it tell the contribution (the load) of each feature (column) of the corresponding Principal Component Axis direction with column variance $$ as shown above.

$$ PC_i = v_{1i}X_1 + v_{2i}X_2 + \dots + v_{pi}X_p $$

Since vectors in $V$ are orthonormal, the $v$'s inside $V$ is between -1 and 1. When a $v$ in a row is close to zero means the feature has little concern to that Principal Components Axis.  And when a $v$ is close to 1 (or -1) it means it make important contribution to the positive (or opposite) direction of the Principal Component Axis.  

Combining with domain knowledge, knowing the Loading of different features on Principal Components may help to interpret the real business/scientific meaning of the Principal Components discovered. 

**Scores ($U\Sigma$)** : If we did'nt do any dimension reduction and use the full SVD decomposition, the product of $U\Sigma$ is a n x p matrix. Let set it to $Z$.

$$Z=U\Sigma$$ 

Each row of $Z$ tells the transformed feature values of each sample of in the space using the Principle Components as the basis.  Since vectors in $V$ is orthonormal, features in this transformed space is independent and the feature variance is $\lambda_i = \frac{\sigma_i^2}{n-1}$ as shown above.

**Biplot of Loadings and Scores** : We can plot both the Loading and Scores on a single graph with 2 Principle Components (usually PC1 and PC2) as the x-axis and y-axis of the graph.  

- Points (dots) on the graph will represent the score value of samples in the space of the 2 Principle Components.  We can observe if there is any clustering of data points in the space of the 2 Principle Components.

- Arrows (vector) originating from the origin of the graph represents the Loading of different original features with respect to the 2 Principle Components of the graph.  An arrow pointing to the same general (or opposite ) direction of a Principle Component indicate its correlation (or negatively correlated) with the Component.  An the length of the arrow indicates the strength of the correlation.  

### Choosing Number of Components
PCA makes use of Singular Value Decomposition (SVD) to preserve information in a data set by transforming data along the major "Principal Axes" so as reduce the no. of features.  We would like to preserve the variance (information) in the dataset with reduce the no. of transformed features to simply model complexity.



Elbow method ... plotting Scree plot  ... diminishing return of increase in variance with increase in number of Components

Or plot cumulative variance explained vs no. of component and set up thershold on % of variance to reach stop increase number of Components when the threshold is reach 

Bootstrapping/cross-validation to see stability of variance explained for chossen number of Components

Trade off of Interpretability vs Fidelity 

Bootstrapping to see stability of varaince explained

### Choosing Number of Components

PCA makes use of Singular Value Decomposition (SVD) to preserve information in a dataset by transforming data along the major "Principal Axes" so as to reduce the number of features. The primary objective is to preserve the maximum amount of **Variance** (information) in the dataset while reducing the number of transformed features ($k$) to simplify model complexity.

There is no single "correct" number of components ($k$), some methods exist to balance between data compression and information loss.

***1. The Scree Plot (The Elbow Method)***

**Scree Plot** plots the Explained Variance (the Eigenvalues) (y-axis) against the Number of Components (x-axis).  Because SVD sorts singular values in descending order, the plot typically shows a steep drop-off followed by a "flat tail."

- **Diminishing Returns:** The first few components usually capture the signal, while the later components capture noise (small variance).

- **The Elbow:** Look for the "kink" or "elbow" in the curve where the steep drop levels off. This point marks the diminishing return where adding more components contributes little new information.

***2. Cumulative Explained Variance Threshold***
This method set a threshold for the total information want to keep (e.g., 90% or 95%).

Recall that the proportion of variance explained (PVE) by the $i$-th component is:

$$ \text{PVE}_i = \frac{\lambda_i}{\sum_{j=1}^{p} \lambda_j} $$

The **Cumulative PVE** for the top $k$ components is:

$$ \text{Cumulative PVE}_k = \sum_{i=1}^{k} \text{PVE}_i $$

- Calculate the cumulative sum of the explained variance ratios.
- Select the smallest integer $k$ such that $\text{Cumulative PVE}_k \ge \text{Threshold}$.


***Stability Analysis (Bootstrapping)***
In real-world data, eigenvalues can be unstable due to outliers or sampling noise. If a component represents real signal, its explained variance should remain stable if we slightly change the dataset.  And we could verify that using Bootstrapping (resampling with replacement and cross-validate result) to observe stability of result across resampling result. 


***Trade-off: Interpretability vs. Fidelity***
Finally, the choice of $k$ depends on the downstream application of the PCA result.

*   **Interpretability ($k=2$ or $3$):** If the goal is **Data Visualization** (e.g., Biplots), we are will to choose $k=2$ or $k=3$. We accept a higher loss of information in exchange for the ability to "see" the data structure.

*   **Fidelity ($k$ is higher):** If the goal is **Machine Learning** (e.g., using PCA outputs as inputs for a Classifier), we prioritize keeping enough variance to ensure the model has all necessary information, even if we cannot visualize it.

*   **Heuristic: Kaiser's Rule**
A simple rule of thumb often used in software is to drop any component with an Eigenvalue $\lambda < 1$. Since the input data is standardized (variance = 1), a component with $\lambda < 1$ explains *less* variance than a single original feature, suggesting it is not useful.