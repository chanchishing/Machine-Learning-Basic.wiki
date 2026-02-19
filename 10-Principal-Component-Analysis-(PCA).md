## Singular Value Decomposition and PCA

PCA makes use of Singular Value Decomposition (SVD) to preserve information in a data set by transforming data along the major "Principal Axes" so as to reduce the number of features.

SVD is a method for breaking a matrix down into three simpler, specific matrices. It allows us to simplify complex data, remove noise, and uncover the underlying patterns in a dataset.

For a matrix $X$ (which represents your data), SVD states that you can factorize it into the product of three specific matrices:

$$X=U\Sigma V^T$$
 
Where:

*   $X$: The original matrix (dimensions $n \times p$). $X$ does not need to be square. It can be rectangular.
*   $U$: The Left Singular Vectors ($n \times n$). This is an **Orthogonal** matrix (meaning its columns are **orthonormal** vectors with unit length).
*   $\Sigma$: The Singular Values ($n \times p$). This is a diagonal matrix. The numbers on the diagonal are non-negative and are sorted in descending order. These numbers represent the "strength" or "importance" of the patterns found.
*   $V^T$: The Right Singular Vectors ($p \times p$). This is the transpose of an **Orthogonal** matrix (meaning its rows are **orthonormal** vectors with unit length).

To understand SVD intuitively, imagine SVD as a machine that transforms a vector in space (moves it, stretches it, rotates it). SVD tells us that any linear transformation, no matter how complex, can be broken down into three simple steps:

1.  **Rotate:** The matrix $V^T$ rotates (or reflects) the vector to align it with the axes.
2.  **Stretch:** The matrix $\Sigma$ stretches (or shrinks) the vector along those axes. The amount of stretching is determined by the singular values.
3.  **Rotate again:** The matrix $U$ rotates the vector again to its final position.

### The Power of "Truncated SVD"

Because the singular values in $\Sigma$ are sorted from largest to smallest, the first few values contain the most information about the matrix. The small values at the bottom usually represent noise.
 
We can keep the top $k$ singular values and throw away the rest. This creates a "low-rank approximation" of the original matrix.

**Result:** We have a smaller matrix ($n \times k$) where $k < p$ that requires less memory but still retains 95-99% of the important structure of the original data.

### PCA 

*   **PCA's Goal:** Keep the directions with the highest **Variance** and throw away the rest (In general, data with higher variance embeds more information).
*   **Truncated SVD's Goal:** Keep the components with the largest **Singular Values** and throw away the rest.

PCA relies on the property of SVD applied on a **mean-centered** input matrix. Therefore, the input dataset **MUST** be pre-processed to center to the mean before running SVD (unless calling a library that will do the preprocessing under the hood).  

#### - Covariance Matrix is related to the term $X^TX$ (for a mean centered $X$)

The section below shows that for a **mean-centered** dataset $X$, the sample covariance matrix is $\frac{1}{n-1}X^TX$.  

For an element $x_{ij}$ in $X$, it represents the value of the $j$-th feature (column) for the $i$-th sample (row).

Assume the data is **Centered**, which means the mean of every column is 0 ($\bar{x}_j = 0$ for all $j$).

$$
X = \begin{bmatrix}
x_{11} & x_{12} & \dots & x_{1p} \\
x_{21} & x_{22} & \dots & x_{2p} \\
\vdots & \vdots & \ddots & \vdots \\
x_{n1} & x_{n2} & \dots & x_{np}
\end{bmatrix}
$$

By definition, the sample covariance between any two feature vectors (columns) $j$ and $k$ is:

$$ c_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k) $$

Since the data is **centered**, we know that $\bar{x}_j = 0$ and $\bar{x}_k = 0$. The formula simplifies to:

$$ c_{jk} = \frac{1}{n-1} \sum_{i=1}^{n} (x_{ij} \cdot x_{ik}) $$

Note that the term $\sum_{i=1}^{n} x_{ij} x_{ik}$ is actually the **Dot Product** of column $j$ and column $k$.

We can break down the multiplication of $X^TX$ as multiplying row $j$ of $X^T$ by column $k$ of $X$. The dot product of the $j$-th and $k$-th column vectors is:

$$ (X^TX)_{jk} = \sum_{i=1}^{n} x_{ij} x_{ik} $$

To get the full covariance matrix ($C$), we simply multiply the matrix $X^TX$ by the scaling factor $\frac{1}{n-1}$:

$$ C = \frac{1}{n-1} X^T X $$

This matrix $C$ is now the Covariance Matrix of the **mean centered** matrix $X$, where:
- The diagonal elements $(j,j)$ are the **Variances** of feature $j$.
- The off-diagonal elements $(j,k)$ are the **Covariances** between feature $j$ and feature $k$.


#### - Connecting PCA and SVD

Having learned that $\frac{1}{n-1}X^TX$ is the covariance matrix of a mean-centered matrix $X$, we can now connect the concepts of PCA and SVD. Let $X$ be a mean-centered matrix and apply SVD on it.

$$
\begin{alignat*}{4}
&& X &= U\Sigma V^T && \\
&& X^TX &= (U\Sigma V^T)^T (U\Sigma V^T) && \text{Substitute definition of $X$}\\
&& X^TX &= V \Sigma^T U^T U\Sigma V^T && \text{Apply transpose rule } (ABC)^T = C^T B^T A^T\\
&& X^TX &= V \Sigma^T (I) \Sigma V^T && U^TU=I~\because U \text{ is orthogonal}\\
&& X^TX &= V (\Sigma^T \Sigma) V^T && \\
&& \dfrac{1}{n-1}X^TX &= V \left(\dfrac{\Sigma^T \Sigma}{n-1}\right) V^T &&\text{Multiply scalar $\dfrac{1}{n-1}$ to both sides}\\
&& C&= V \left(\dfrac{\Sigma^T \Sigma}{n-1}\right) V^T &&\\
\end{alignat*}
$$

The standard **Spectral Decomposition (Eigendecomposition)** of a covariance matrix (which is a Symmetric Matrix) is defined as:

$$ C = Q \Lambda Q^T $$

*   $Q$: Matrix of Eigenvectors
*   $\Lambda$: Diagonal matrix of Eigenvalues ($\lambda$)

By comparing our derived equation ($C = V \left( \frac{\Sigma^T \Sigma}{n-1} \right) V^T$) with the standard definition ($C = Q \Lambda Q^T$), we can conclude two things:

1.  The Eigenvectors ($Q$) are the Right Singular Vectors ($V$).
2.  The Eigenvalues ($\Lambda$) are related to the Singular Values ($\Sigma$) by the following formula:

$$ \Lambda = \frac{\Sigma^T \Sigma}{n-1} $$

Or, for each individual component $i$:

$$ \lambda_i = \frac{\sigma_i^2}{n-1} $$

The Variance ($\lambda$) is the average of the squared Singular Values ($\sigma^2$) (Sums of Squares).

### Interpreting PCA Results

We can get further insight from the SVD decomposition result of $X$ in PCA ($X=U\Sigma V^T$).

**Loadings ($V$):**
Each **column** of $V$ (or row of $V^T$) tells us the contribution (the weight) of each original feature to the corresponding Principal Component Axis.

$$ PC_i = v_{1i}X_1 + v_{2i}X_2 + \dots + v_{pi}X_p $$

Since the vectors in $V$ are orthonormal, the values of $v$ are between -1 and 1.
*   **Close to 0:** The feature has little impact on that Principal Component.
*   **Close to 1 (or -1):** The feature makes a significant contribution to the direction of that Principal Component.

Combining this with domain knowledge helps interpret the real business/scientific meaning of the discovered components (e.g., "Tech Sector" vs "Energy Sector").

**Scores ($U\Sigma$):**
If we don't perform dimension reduction and use the full SVD decomposition, the product $U\Sigma$ is an $n \times p$ matrix. Let's call it $Z$.

$$Z=U\Sigma$$ 

Each row of $Z$ represents the transformed feature values of a sample in the new Principal Component space. Since vectors in $V$ are orthonormal, features in this transformed space are independent (uncorrelated), and the feature variance is $\lambda_i = \frac{\sigma_i^2}{n-1}$ as shown above.

**Biplot of Loadings and Scores:**
We can plot both the Loadings and Scores on a single graph with 2 Principal Components (usually PC1 and PC2) as the axes.

*   **Points (Dots):** Represent the **Score** value of samples. We can observe if there is any clustering of data points in the new space.
*   **Arrows (Vectors):** Originating from the center, these represent the **Loading** of original features.
    *   **Direction:** An arrow pointing in the same general direction as a Principal Component indicates a positive correlation.
    *   **Length:** Indicates the strength of the feature's contribution to the variance.

### Choosing Number of Components

PCA makes use of Singular Value Decomposition (SVD) to preserve information in a dataset by transforming data along the major "Principal Axes" so as to reduce the number of features. The primary objective is to preserve the maximum amount of **Variance** (information) in the dataset while reducing the number of transformed features ($k$) to simplify model complexity.

There is no single "correct" number of components ($k$), but several methods exist to balance data compression and information loss.

***1. The Scree Plot (The Elbow Method)***

A **Scree Plot** plots the Explained Variance (the Eigenvalues) on the y-axis against the Component Number on the x-axis. Because SVD sorts singular values in descending order, the plot typically shows a steep drop-off followed by a "flat tail."

*   **Diminishing Returns:** The first few components usually capture the signal, while the later components capture noise.
*   **The Elbow:** Look for the "kink" or "elbow" in the curve where the steep drop levels off. This point marks the diminishing return where adding more components contributes little new information.

***2. Cumulative Explained Variance Threshold***

This method sets a quantitative threshold for the total information to keep (e.g., 90% or 95%).
Recall that the proportion of variance explained (PVE) by the $i$-th component is:

$$ \text{PVE}_i = \frac{\lambda_i}{\sum_{j=1}^{p} \lambda_j} $$

The **Cumulative PVE** for the top $k$ components is:

$$ \text{Cumulative PVE}_k = \sum_{i=1}^{k} \text{PVE}_i $$

Procedure:
1.  Calculate the cumulative sum of the explained variance ratios.
2.  Select the smallest integer $k$ such that $\text{Cumulative PVE}_k \ge \text{Threshold}$.

***3. Stability Analysis (Bootstrapping)***

In real-world data, eigenvalues can be unstable due to outliers or sampling noise. If a component represents a real signal, its explained variance should remain stable if we slightly change the dataset. We can verify this using **Bootstrapping** (resampling with replacement) to observe the stability of the variance explained across multiple resampled datasets.

***4. Trade-off: Interpretability vs. Fidelity***

Finally, the choice of $k$ depends on the downstream application.

*   **Interpretability ($k=2$ or $3$):** If the goal is **Data Visualization** (e.g., Biplots), we are usually willing to choose $k=2$ or $k=3$. We accept a higher loss of information in exchange for the ability to "see" the data structure.
*   **Fidelity ($k$ is higher):** If the goal is **Machine Learning** (e.g., using PCA outputs as inputs for a Classifier), we prioritize keeping enough variance (e.g., 95-99%) to ensure the model has all necessary information, even if we cannot visualize it.

***Heuristic: Kaiser's Rule***
A simple rule of thumb often used in software is to drop any component with an Eigenvalue $\lambda < 1$. Since standardized input data has a variance of 1, a component with $\lambda < 1$ explains *less* variance than a single original feature, suggesting it is not useful.