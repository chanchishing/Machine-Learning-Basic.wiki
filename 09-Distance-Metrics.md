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





