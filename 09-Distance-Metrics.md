## Manhattan Distance (L1 Norm)

$$ d_{Manhattan}(x,y)=\sum_{j=1}^p \left|x_j-y_j\right| = \left\lVert x-y\right\rVert_{1}$$

- Sum of absolute difference like navigating city blocks
- Less sensitive to outliners, more efficient computationally (no squaring)

## Euclidean Distance (L2 Norm)

$$d_{Euclidean}(x,y) = \sqrt{\sum_{j=1}^p (x_j-y_j)^2}=\left\lVert x-y\right\rVert_{2}$$

- Straight-line distance through feature space
- Pythagorean theorem in $p$ dimensions

## Cosine Similarity

$$\text{Similarity} = \dfrac{x \cdot y} {\left\lVert x \right\rVert \left\lVert y\right\rVert}=\dfrac {\sum x_j y_j}{\sqrt
{\sum x_j^2}\sqrt{\sum y_j^2}} $$


- For Sparse and Text data (word frequencies)
- Measure angle, not magnitude
- For case where scale varies but direction matters
- Convert to distance $d=1-similarity$
- Range: $-1$ (opposite) to $+1$ (identical direction)

## Correlation Distance

$$d_{corr}(x,y) = 1-corr(x,y) $$

where

$$corr(x,y) = \dfrac {cov(x,y)}{\sigma_x \sigma_y}$$

- Capture shape similarity
- Range: 0 (perfect correlation) to 2 (if $corr(x,y)=-1$), perfect anti-correlations)
- Invariant to scale and shift
- When pattern matters more than absolute values
- Gene expression profiles
- Time series analysis

## Importance of Standardization on distance-based metrics

- Large-scale feature dominate distance calculation, therefore feature standardization is required

$$z_j = \dfrac {x_j-\mu_j}{\sigma_j}$$

## Gower Distance

The Gower Distance between two observations $i$ and $j$ is calculated as the weighted average of the distances across all $k$ features:

$$G(i, j) = \frac{\sum_{k=1}^{p} w_{ijk} d_{ijk}}{\sum_{k=1}^{p} w_{ijk}}$$

Where:
*   $p$: Total number of features.
*   $d_{ijk}$: The specific distance between $i$ and $j$ for the $k$-th feature.
*   $w_{ijk}$: The weight of the $k$-th feature. Typically $w_{ijk}=1$, but it becomes $0$ if the value is missing in either $i$ or $j$.

- Gower Distance is a metric designed to calculate the distance between entities with **mixed data types** (Numerical, Categorical, and Ordinal) within the same dataset.

- If a feature is missing ($NA$) for a pair, Gower Distance simply excludes that feature from both the numerator and denominator ($w_{ijk}=0$), preventing the calculation from failing.


### Calculation of $d_{ijk}$ by Data Type

Gower Distance applies different logic based on the feature type:

#### 1. Quantitative (Numerical)
The distance is the absolute difference divided by the total range of that feature in the dataset:
$$d_{ijk} = \frac{|x_{ik} - x_{jk}|}{R_k}$$
*   $R_k$: The range (max - min) of feature $k$. This ensures the value is normalized between 0 and 1.

#### 2. Qualitative (Categorical/Nominal)
The distance is binary (All-or-Nothing):

$$d_{ijk} = 
\begin{cases} 
0, & \text{if } x_{ik} = x_{jk} \\
1, & \text{if } x_{ik} \neq x_{jk} 
\end{cases}$$

#### 3. Ordinal
Features like "Low, Medium, High" are first converted to ranks ($1, 2, 3...$), and then treated as **Numerical** data using the range normalization formula.

## Mahalanobis Distance

Mahalanobis Distance is a measure of the distance between a point and a distribution.  Unlike Euclidean distance, which treats all directions equally, Mahalanobis distance accounts for the **correlations** between variables and is **scale-invariant**.

It is widely preferred for **high-dimensional data** and **outlier detection** because it effectively measures how many standard deviations a point is away from the mean of a multivariate distribution.

The Mahalanobis distance of a multivariate vector $\mathbf{x}$ from a group of values with mean $\mathbf{\mu}$ and covariance matrix $S$ is defined as:

$$d_M(\mathbf{x}, \mathbf{\mu}) = \sqrt{(\mathbf{x} - \mathbf{\mu})^T S^{-1} (\mathbf{x} - \mathbf{\mu})}$$

To calculate the distance between two points $\mathbf{x}$ and $\mathbf{y}$:

$$d_M(\mathbf{x}, \mathbf{y}) = \sqrt{(\mathbf{x} - \mathbf{y})^T S^{-1} (\mathbf{x} - \mathbf{y})}$$

Where:
*   $\mathbf{x}, \mathbf{y}$: Vectors in multivariate space.
*   $S$: The **Covariance Matrix**, which captures how features vary together.
*   $S^{-1}$: The inverse of the covariance matrix (used to "whiten" or decorrelate the data).

- **Robustness in High Dimensions:** Mahalanobis Distance remains effective even when features have different variances or are linearly dependent.
- **Outlier Detection:** Mahalanobis Distance is the standard metric for identifying multivariate outliers (points that look normal in 1D but are anomalies in multi-D).
- **Limitation:** Mahalanobis Distance requires the number of samples to be greater than the number of dimensions to ensure the covariance matrix $S$ is non-singular (invertible).


### Why use Mahalanobis over Euclidean?

1.  **Handles Correlation:** Euclidean distance assumes features are independent (orthogonal). If two features are highly correlated (e.g., Height and Weight), Euclidean distance double-counts their impact. Mahalanobis distance removes this redundancy.
2.  **Scale Invariance:** Euclidean distance is sensitive to units (e.g., meters vs. kilometers). Mahalanobis distance automatically scales the data based on its variance, eliminating the need for manual normalization like Min-Max scaling.
3.  **Shape of Distribution:** While Euclidean distance assumes a spherical distribution, Mahalanobis distance accounts for an **ellipsoidal** distribution of data points.





