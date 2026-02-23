# K-Means Convergence Proof

These notes cover the proof that the K-Means algorithm converges by minimizing the Within-Cluster Sum of Squares (WCSS) objective function.

---

## 1. Objective Function (Red Text)

K-means aims to minimize the **Within-Cluster Sum of Squares (WCSS)**.

The objective function $J$ is defined as:

$$
J(C, \mu) = \sum_{k=1}^{K} \sum_{i \in C_k} ||x_i - \mu_k||^2
$$

**Where:**
*   $C = \{C_1, ..., C_K\}$: The set of cluster assignments.
*   $\mu = \{\mu_1, ..., \mu_K\}$: The set of centroids.
*   $x_i$: Data points.

---

## 2. The Algorithm Loop (Red Text)

The algorithm repeats the following two steps until convergence (when assignments stop changing):

### Step A: Assignment Step
Assign every point $i$ to the closest centroid $k$.

$$
C_k^{(t)} = \{i : ||x_i - \mu_k^{(t-1)}||^2 \le ||x_i - \mu_{k'}^{(t-1)}||^2 \quad \forall k' \}
$$

### Step B: Update Step
Update the centroids $\mu$ by calculating the mean of the points assigned to that cluster.

$$
\mu_k^{(t)} = \frac{1}{|C_k^{(t)}|} \sum_{i \in C_k^{(t)}} x_i
$$

> **Note on Convergence Graph:** The graph in the bottom right shows the value of the objective function ($J$) on the Y-axis decreasing with every step (Assignment $A_1$, Update $U_1$, $A_2$, $U_2$, etc.).

---

## 3. Proof: Assignment Step Decreases J (Green Text)

**Claim:** The assignment step cannot increase $J$.

**Proof:**
For each data point $x$, we choose a specific cluster $k^*$ that minimizes the squared Euclidean distance.

$$
k^* = \underset{k}{\text{argmin}} ||x_i - \mu_k||^2
$$

Because we specifically choose the minimum distance, the following inequality holds for all other possible clusters $k'$:

$$
||x_i - \mu_{k^*}||^2 \le ||x_i - \mu_{k'}||^2 \quad \forall k' \in \{1, \dots, K\}
$$

Since the distance for every individual point decreases (or stays the same), the total sum of squares must also decrease (or stay the same).

$$
\Rightarrow J(C^{(t)}, \mu^{(t-1)}) \le J(C^{(t-1)}, \mu^{(t-1)})
$$

---

## 4. Proof: Update Step Decreases J (Yellow Text)

**Claim:** The update step doesn't increase $J$.

**Proof:**
We hold the cluster assignments $C$ fixed and optimize the centroids $\mu$. We want to find the $\mu_k$ that minimizes the sum of squared errors.

$$
\mu_k^* = \underset{\mu}{\text{argmin}} \sum_{i \in C_k} ||x_i - \mu_k||^2
$$

To find the minimum, we take the derivative of the loss function with respect to $\mu$ and set it to zero (finding the stationary point):

1.  **Derivative:**
    $$
    \frac{\partial}{\partial \mu} \sum_{i \in C_k} ||x_i - \mu||^2 = -2 \sum_{i \in C_k} (x_i - \mu) = 0
    $$

2.  **Solve for $\mu$:**
    $$
    \sum_{i \in C_k} x_i - \sum_{i \in C_k} \mu = 0
    $$
    Since $\mu$ is a constant in the summation, $\sum \mu$ becomes the count of points in the cluster ($|C_k|$) times $\mu$:
    $$
    \sum_{i \in C_k} x_i - |C_k|\mu = 0
    $$
    $$
    |C_k|\mu = \sum_{i \in C_k} x_i
    $$

3.  **Result:**
    $$
    \mu = \frac{\sum x_i}{|C_k|}
    $$

**Conclusion:** The optimal centroid position is the **mean** of the points in the cluster. Since the function is convex (quadratic), setting the gradient to 0 ensures a global minimum for this step.

$$
J_A^{(t)} \le J^{(t-1)}
$$