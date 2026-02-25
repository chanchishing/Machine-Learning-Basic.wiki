## SVD Imputation (Matrix Completion)

Missing data is a common problem in real-world datasets. While simple methods like "Mean Imputation" exist, they fail to capture complex relationships. **SVD Imputation** (also known as **Iterative SVD** or **Matrix Completion**) fills missing values by exploiting the **correlations** (redundancy) in the data.

### 1. The Intuition: "Low Rank" Assumption

SVD Imputation relies on a fundamental belief: **"Real-world data is redundant."**

**The "Netflix" Analogy:**
Imagine a matrix where Rows are **Users** and Columns are **Movies**.
*   User A likes *Terminator* and *Robocop*.
*   User A has a missing value for *Die Hard*.
*   **SVD Logic:** The algorithm analyzes the matrix and finds a latent "Action Movie" factor. Since User A scores high on other Action movies, the algorithm predicts User A will also score high on *Die Hard*.

Mathematically, this implies the matrix has a **Low Rank**. The data depends on a small number of underlying factors ($M$), rather than random noise.

---

### 2. Mathematical Formulation

Based on the lecture slides, we approximate the data matrix $X$ using a Low-Rank approximation of rank $M$:

$$ \hat{X} = A B^T $$

Where:
*   **$X$**: The Data Matrix ($N \times P$).
*   **$A$**: The **Row Factors** ($N \times M$). (Represents the Users/Samples).
*   **$B$**: The **Column Factors** ($P \times M$). (Represents the Items/Features).
*   **$M$**: The number of latent factors (the rank).

**The Reconstruction Formula:**
To predict a specific value $\hat{x}_{ij}$ (Row $i$, Column $j$), we sum the product of their factors across all $M$ components:

$$ \hat{x}_{ij} = \sum_{m=1}^{M} a_{im} b_{jm} $$

*   $a_{im}$: The score of Row $i$ for Factor $m$.
*   $b_{jm}$: The score of Column $j$ for Factor $m$.

---

### 3. The Algorithm (Iterative SVD)

Standard SVD cannot run on a matrix with missing values (`NaN`). To solve this "Chicken and Egg" problem, we use an **Iterative Algorithm**.

#### Step 1: Initialization
We cannot start with empty holes. We fill the missing values with a placeholder, typically the **Mean** of that column.

For every missing entry $(i, j)$:
$$ x_{ij}^{(0)} = \bar{x}_j $$

*   *Status:* We now have a full matrix $X^{(0)}$, but the filled values are just averages with no correlation structure.

#### Step 2: Low-Rank Approximation (The Learning Step)
We perform SVD on the currently filled matrix $X^{(t)}$. We truncate the SVD to keep only the top $M$ components to capture the signal and ignore the noise.

This yields our factor matrices for iteration $(t+1)$:
$$ A^{(t+1)}, B^{(t+1)} = \text{SVD}_M(X^{(t)}) $$

#### Step 3: Imputation (The Update Step)
We use the new factors $A$ and $B$ to predict what the values *should* be.

**Crucially**, we only update the **missing** values. We leave the observed (known) data exactly as it is.

For every missing spot $(i, j)$:
$$ x_{ij}^{(t+1)} = \sum_{m=1}^{M} a_{im}^{(t+1)} b_{jm}^{(t+1)} $$

*   *Status:* The missing values are now replaced with "smarter" guesses derived from the correlations found in Step 2.

#### Step 4: Repeat
Go back to **Step 2**.
*   Run SVD on this *new* matrix $X^{(t+1)}$.
*   Because the guesses are better, the SVD will find cleaner patterns ($A$ and $B$).
*   Because $A$ and $B$ are cleaner, the next imputation will be even more accurate.

**Stop** when the values stop changing (Convergence).

---

### Summary of the Flow
1.  **Start:** Fill holes with the Column Mean ($\bar{x}_j$).
2.  **Factorize:** Break the matrix into Row Factors ($A$) and Column Factors ($B$).
3.  **Predict:** Calculate $\sum a_{im} b_{jm}$ to estimate missing values based on latent correlations.
4.  **Update:** Put those new predictions into the missing slots (keeping real data fixed).
5.  **Loop:** Repeat until the matrix stabilizes.