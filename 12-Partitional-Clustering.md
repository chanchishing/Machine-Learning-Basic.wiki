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

Probabilisitic Clustering using [EM Algorithm (Expectation Maximization)](https://github.com/chanchishing/Data-Mining-Methods/wiki/Module-3-%E2%80%90-Cluster#probabilistic-clustering) can be found here.

## Choosing Number of Clusters (K)

[**Elbow Method**](https://github.com/chanchishing/Machine-Learning-Basic/wiki/10-Principal-Component-Analysis-(PCA)#choosing-number-of-components) similar to that of choosing number of components in PCA can be employed but plotting the **Within-Cluster Sum of Squares (WCSS)* against the number of Cluster.

