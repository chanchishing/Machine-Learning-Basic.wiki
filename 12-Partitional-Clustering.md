## K-Means Clustering

### Objective Function

K-means aims to minimize the **Within-Cluster Sum of Squares (WCSS)**.

The objective function $J$ is defined as:

$$
J(C, \mu) = \sum_{k=1}^{K} \sum_{i \in C_k} \left\lVert x_i - \mu_k \right\rVert^2
$$

**Where:**
*   $C = \{C_1, ..., C_K\}$: The set of cluster assignments.
*   $\mu = \{\mu_1, ..., \mu_K\}$: The set of centroids.
*   $x_i$: Data points.

### The Algorithm

The algorithm repeats (loop) the following two steps until convergence (when assignments stop changing):

#### Step A: Assignment Step
At the $t$-th iteration  of the loop, assign every point $i$ to the closest centroid $k$. ($k'$ represents an iterator cycles through every available cluster ID. $\\{1,2, \cdots, K\\}$)


$$
C_k^{(t)} = \left\\{i : \left\lVert x_i - \mu_k^{(t-1)}\right\rVert^2 \le \left\lVert x_i - \mu_{k'}^{(t-1)}\right\rVert^2 \quad \forall k' \right\\}
$$

#### Step B: Update Step
Update the centroids $\mu$ by calculating the mean of the points assigned to that cluster.

$$
\mu_k^{(t)} = \frac{1}{|C_k^{(t)}|} \sum_{i \in C_k^{(t)}} x_i
$$

## K-Means Clustering Convergency

### Proof: Assignment Step Decreases J

**Claim:** The assignment step cannot increase $J$.

**Proof:**
For each data point $x$, we choose a specific cluster $k^*$ that minimizes the squared Euclidean distance.

$$
k^* = \underset{k}{\text{argmin}} \left\lVert x_i - \mu_k\right\rVert^2
$$

Because we specifically choose the minimum distance, the following inequality holds for all other possible clusters $k'$:

$$
\left\lVert x_i - \mu_{k^*}\right\rVert^2 \le \left\lVert x_i - \mu_{k'}\right\rVert^2 \quad \forall k' \in \\{1, \dots, K\\}
$$

Since the distance for every individual point decreases (or stays the same), the total sum of squares must also decrease (or stay the same).

$$
\Rightarrow J(C^{(t)}, \mu^{(t-1)}) \le J(C^{(t-1)}, \mu^{(t-1)})
$$

### Proof: Update Step Decreases J

**Claim:** The update step doesn't increase $J$.

**Proof:**
We hold the cluster assignments $C$ fixed and optimize the centroids $\mu$. We want to find the $\mu_k$ that minimizes the sum of squared errors.

$$
\mu_k^* = \underset{\mu}{\text{argmin}} \sum_{i \in C_k} \left\lVert x_i - \mu_k \right\rVert^2
$$

To find the minimum, we take the derivative of the loss function with respect to $\mu$ and set it to zero (finding the stationary point):

1.  **Derivative:**
    
$$
\frac{\partial}{\partial \mu_k} \sum_{i \in C_k} \left\lVert x_i - \mu_k\right\rVert^2 = -2 \sum_{i \in C_k} (x_i - \mu_k) = 0
$$

2.  **Solve for $\mu_k$:**
    
$$
\sum_{i \in C_k} x_i - \sum_{i \in C_k} \mu_k = 0
$$
    
Since $\mu_k$ is a constant in the summation, $\sum \mu_k$ becomes the count of points in the cluster ($|C_k|$) times $\mu_k$:

$$\sum_{i \in C_k} x_i - |C_k|\mu_k = 0$$

$$
|C_k|\mu_k = \sum_{i \in C_k} x_i
$$

$$
\mu_k = \frac{\sum x_i}{|C_k|}
$$

**Conclusion:** The optimal centroid position is the **mean** of the points in the cluster. Since the function is convex (quadratic), setting the gradient to 0 ensures a global minimum for this step.

$$
J_A^{(t)} \le J^{(t-1)}
$$

## Probabilistic Clustering

Probabilisitic Clustering (Gaussian Mixture Models-GMMs) using [EM Algorithm (Expectation Maximization)](https://github.com/chanchishing/Data-Mining-Methods/wiki/Module-3-%E2%80%90-Cluster#probabilistic-clustering) can be found here.


## Choosing Number of Clusters (K)

There are two primary methods for determining the optimal number of clusters ($K$) in K-Means.

### 1. The Elbow Method
Similar to [choosing the number of components in PCA](https://github.com/chanchishing/Machine-Learning-Basic/wiki/10-Principal-Component-Analysis-(PCA)#choosing-number-of-components), the Elbow Method involves plotting the **Within-Cluster Sum of Squares (WCSS)** against the number of clusters ($K$).

*   **Goal:** Identify the "elbow" point where adding more clusters no longer significantly reduces the WCSS.
*   **Limitation:** WCSS only measures **cohesion** (how close cluster members are to their centroid). It does not measure **separation** (how distinct the clusters are from one another).

### 2. Silhouette Score
The **Silhouette Score** is a more robust metric because it evaluates **both** cohesion and separation. It is calculated for each data point $i$ as:

$$ s_i = \dfrac{b_i - a_i}{\max(a_i, b_i)} $$

**Where:**
*   $a_i$: **Cohesion**. The average distance between point $i$ and all other points in the **same** cluster.
*   $b_i$: **Separation**. The average distance between point $i$ and all points in the **nearest** neighbouring cluster (i.e., the cluster that $i$ would belong to if it were not in its current cluster).
*   The denominator acts as a normalization factor to bound the score between -1 and +1

#### Interpretation of the Score
The mean of all $s_i$ values represents the overall Silhouette Score, ranging from -1 to +1:

*   **Close to +1 (Excellent):** The point is far away from neighbouring clusters and close to its own cluster members.
*   **Close to 0 (Overlapping):** The point is on or very close to the decision boundary between two neighbouring clusters.
*   **Negative (Wrong Assignment):** The point is closer to a neighbouring cluster than to its assigned cluster, indicating it may have been assigned to the wrong group.

### 3. Dunn Index
The **Dunn Index (DI)** focuses on identifying clusters that are compact and well-separated. It is defined as the ratio of the **minimum inter-cluster distance** to the **maximum intra-cluster distance**.

$$ DI = \dfrac{\min_{1 \le i < j \le K} \delta(C_i, C_j)}{\max_{1 \le k \le K} \Delta(C_k)} $$

**Where:**
*   $\delta(C_i, C_j)$: **Inter-cluster distance**. The distance between cluster $C_i$ and cluster $C_j$ (separation).
*   $\Delta(C_k)$: **Intra-cluster distance**. The distance between elements within cluster $C_k$, often representing the "diameter" of the cluster (cohesion).

#### Interpretation of the Score
*   **Higher Value (Better):** A higher Dunn Index indicates that the clusters are compact (small denominator) and far apart from each other (large numerator).
*   **Goal:** Maximize the index. The $K$ value that yields the highest Dunn Index is often considered the optimal number of clusters.
*   **Limitation:** As the number of clusters increases, the calculation becomes computationally expensive, and the index is highly sensitive to noise and outliers.
