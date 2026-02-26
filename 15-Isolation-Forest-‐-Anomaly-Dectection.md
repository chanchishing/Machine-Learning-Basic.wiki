## Anomaly Detection: Isolation Forest

**Isolation Forest (iForest)** is an unsupervised learning algorithm for anomaly detection that works on a powerful principle: **Anomalies are few and different.**

### 1. The Intuition: "The Slicing Game"

We have a dataset of points on a 2D plane. The goal is to single-out (isolate) *one* specific point from all others by randomly drawing straight lines (cuts).

*   **Anomalies (Outliers):** These points are "lonely" and sit in sparse regions.
    *   **Result:** You only need a **few random cuts** to separate (single-out) an anomaly from the rest of the data.
    *   *Tree Depth:* Short / Shallow.

*   **Normal Points (Inliers):** These points are "crowded" and sit deep inside dense clusters.
    *   **Result:** You need **many random cuts** to finally separate a single normal point from its neighbors.
    *   *Tree Depth:* Long / Deep.

**Key Idea:** The number of splits required to isolate a sample is equivalent to the path length from the root node to the terminating node. This path length is a measure of normality.

### 2. The Algorithm: Isolation Tree (iTree)

An Isolation Forest is an **Ensemble** method (specifically **Bagging**) that consists of many individual **Isolation Trees**.

#### Step 1: Subsampling
Unlike standard Random Forests which might use the full dataset, Isolation Forest typically uses a **small fixed subsample size** (e.g., $\psi = 256$) to build each tree.
*   **Why?** Small samples prevent "Swamping" (masking of anomalies by too many normal points) and make the algorithm extremely fast.

#### Step 2: Recursive Partitioning
To build a single Isolation Tree from a subsample $X$:

1.  **Select a Feature:** Randomly select a feature $q$ from the dataset.
2.  **Select a Split Value:** Randomly select a split value $p$ between the **max** and **min** values of feature $q$ in the current node.
3.  **Split:** Divide the data into two child nodes:
    *   $X_{left} = \{x \in X | x_q < p\}$
    *   $X_{right} = \{x \in X | x_q \ge p\}$
4.  **Repeat:** Recursively repeat steps 1-3 for each child node by randomly select the split feature $p$ again until:
    *   The node contains only 1 point (Isolating the point).
    *   All data in the node have the same values.
    *   The tree reaches a maximum height limit.

#### Step 3: Ensemble & Scoring

1.  **Training:** Build $t$ separate trees (e.g., 100 trees).
    *   **Crucial:** Each tree is built using a different, random **sub-sample** of size $n$ (typically $n=256$), *regardless* of how large the full dataset is.

2.  **Scoring:** To detect anomalies in the **full** original dataset (or to score new unseen data):
    *   Pass **every** data point $x$ from the full dataset down through **all** $t$ trees in the forest.
    *   For each point, record the path length $h(x)$ in every tree.
    *   Calculate the **Average Path Length** $E(h(x))$ across the forest.
---

### 3. The Anomaly Score

The Path Length $h(x)$ depends on the size of the dataset $n$. To make the score comparable across different datasets, we must **normalize** it.

The Anomaly Score $s(x, n)$ is defined as:

$$ s(x, n) = 2^{-\frac{E(h(x))}{c(n)}} $$

Where:
*   **$E(h(x))$**: The **Average Path Length** of point $x$ across all trees in the forest.
*   **$c(n)$**: The **Average Path Length of unsuccessful search in a Binary Search Tree (BST)**. This serves as the normalization factor.

#### Understanding $c(n)$
Since Isolation Trees are built randomly, they are not perfectly balanced (like a standard BST). A random tree is naturally deeper than a balanced one.

$c(n)$ represents the theoretical average depth of a random tree of size $n$:

$$ c(n) = 2 H(n-1) - \frac{2(n-1)}{n} $$
*(Where $H(i)$ is the harmonic number, estimated as $\ln(i) + 0.577$)*.

**Interpretation:**
*   **$c(n)$** tells us the expected depth of an "average" point.
*   We compare our point's depth **$E(h(x))$** against this average **$c(n)$**.

---

### 4. Interpreting the Score ($s$)

The score $s$ is bounded between 0 and 1.

| Score Range | Condition | Interpretation |
| :--- | :--- | :--- |
| **$s \approx 1$** | $E(h(x)) \ll c(n)$ | **Anomaly:** The point was isolated very quickly (path length is much shorter than average). |
| **$s \approx 0.5$** | $E(h(x)) \approx c(n)$ | **Normal:** The point behaves like an average point. |
| **$s \approx 0$** | $E(h(x)) \gg c(n)$ | **Very Normal:** The point is deep inside a cluster (path length is much longer than average). |

**Decision Rule:**
Typically, a threshold (e.g., $s > 0.6$ or $s > 0.7$) is set. Any point with a score above this threshold is flagged as an anomaly.

### Summary
*   **Intuition:** Anomalies are "lonely" and easier to isolate (Short Paths).
*   **Algorithm:** Build random trees on small subsamples.
*   **Metric:** Compare the average path length of a point to the theoretical average of a random tree.
*   **Result:** Short paths $\rightarrow$ High Score $\rightarrow$ Anomaly.