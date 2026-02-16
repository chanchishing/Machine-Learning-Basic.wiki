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

