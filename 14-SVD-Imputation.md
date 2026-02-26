## SVD Imputation (Matrix Completion)

Missing data is a common problem in real-world datasets. While simple methods like "Mean Imputation" (filling missing values with the average) exist, they often fail to capture the complex relationships between features (correlations).

**SVD Imputation** (often called **Iterative SVD** or **Matrix Completion**) is a sophisticated technique that fills missing values by exploiting the **correlations** (redundancy) in the data.

### 1. The Intuition: "Low Rank" Assumption

SVD Imputation relies on a fundamental belief: **"Real-world data is redundant."** The value of one feature is often implied by the values of other features.

**The "Netflix" Analogy:**
Imagine a matrix where Rows are **Users** and Columns are **Movies**.
*   User A likes *Terminator* and *Robocop*.
*   User A has a missing value for *Die Hard*.
*   **SVD Logic:** SVD analyzes the matrix and finds a latent "Action Movie" concept. Since User A scores high on other Action movies, SVD predicts User A will also score high on *Die Hard*.

Mathematically, this means the matrix has a **Low Rank**. The data doesn't depend on 1000 random variables; it depends on a few underlying factors (like "Genre", "Budget", "Director").

### 2. The Challenge: The "Chicken and Egg" Problem

Standard SVD ($X = U\Sigma V^T$) has a major limitation: **It requires a complete matrix.** You cannot perform matrix multiplication with `NaN` (missing values).

*   To find the patterns (SVD), we need the missing values filled.
*   To fill the missing values, we need the patterns (SVD).

**Solution:** We use an **Iterative Algorithm**. We make a rough guess, find the patterns, update the guess, and repeat.

### 3. The Mathematical Setup

Based on the lecture slides, we approximate the data matrix $X$ using a Low-Rank approximation of rank $M$:

$$ X \approx X_M = U_M \Sigma_M V_M^T = A B^T $$

Where:
*   **$X$**: The Data Matrix ($n \times p$).
*   **$U_M, \Sigma_M, V_M^T$**: The **Truncated SVD** components used to construct the approximation.
    *   **$U_M$**: The top $M$ Left Singular Vectors (Dimensions: **$n \times M$**).
    *   **$\Sigma_M$**: The top $M$ Singular Values. **Note:** This is a square diagonal matrix (Dimensions: **$M \times M$**).
    *   **$V_M^T$**: The top $M$ Right Singular Vectors (Dimensions: **$M \times p$**).
*   **$A$**: The **Row Factors** ($n \times M$). (e.g., User preferences).
    *   Derived from the product of $U_M$ and $\Sigma_M$.
*   **$B$**: The **Column Factors** ($p \times M$). (e.g., Movie characteristics).
    *   Derived from $V_M$ (such that $B^T$ matches the dimension of $V_M^T$).
*   **$M$**: The rank (number of components we keep).

**The Reconstruction Formula:**
To predict a specific value $\hat{x}_{ij}$ (User $i$, Item $j$), we take the dot product of their latent factors:

$$ \hat{x}_{ij} = \sum_{m=1}^{M} a_{im} b_{jm} $$

*   $a_{im}$: How much User $i$ cares about Factor $m$.
*   $b_{jm}$: How much Item $j$ belongs to Factor $m$.

### 4. The Algorithm (Iterative SVD)

Since we cannot run SVD on missing data, we use the following iterative loop until the values stabilize ("converge") to minima (no guarantee of global minima).

#### Step 0: Set-up (Centre Data)

Data needed to be centered (subtracting the mean) before applying SVD-imputation.  This is because, inevitably, **Bias** [e.g. Some users give high ratings to everything (Nice Users). Some movies get high ratings from everyone (Blockbusters)] exists in data. The SVD algorithm will spends all its "energy" (matrix Rank) trying to reproduce the fact that "User A rates everything 4.0" and "User B rates everything 2.0." It wastes dimensions just to model the average.

After data is centered, a "positive" number means "Likes it more than average" and a "negative" number means "Likes it less than average."  SVD can now focus entirely on finding the patterns 

#### Step 1: Initialization (The Rough Guess)
We must start with a full matrix. A common approach is **Mean Imputation**.
For every missing entry $(i, j)$, fill it with the column mean $\bar{x}_j$:

$$ x_{ij}^{(0)} = \bar{x}_j $$

Other choice of initial impute value include Zero Imputation, Random Imputation.  However choice of initial value to impute may affect whether algorithm will converge to converge to different local minima.

#### Step 2: Low-Rank Approximation (The Pattern Finding)
We perform SVD on the currently filled matrix $X^{(t)}$.
We truncate the SVD to keep only the top $M$ components (filtering out noise).

$$ A^{(t+1)}, B^{(t+1)} = \text{SVD}_M(X^{(t)}) $$

This gives us refined matrices $A$ (Users) and $B$ (Items) that capture the strongest correlations in the data.

#### Step 3: Reconstruction & Update (The Imputation)
We use $A$ and $B$ to predict what the values *should* be.
**Crucially**, we only update the **missing** values. We leave the observed (known) data exactly as it is.  The missing values are now replaced with "smarter" guesses based on the correlations found in Step 2

For every missing spot $(i, j)$:

$$ x_{ij}^{(t+1)} = \sum_{m=1}^{M} a_{im}^{(t+1)} b_{jm}^{(t+1)} $$

#### Step 4: Repeat
Go back to **Step 2**.
*   Run SVD on this *new* matrix.
*   Because the guesses are better, the SVD will find cleaner patterns.
*   Because the patterns are cleaner, the next set of guesses will be even better.

**Stop** when the values stop changing (Convergence).

### Implementation Considerations

**Scaling Strategy:**

- Required: If features have different units (e.g., Income vs. Age). SVD is sensitive to magnitude and will bias towards large numbers.
- Not Required: If features share the same scale (e.g., 1-5 Star Ratings, Pixel Intensities). Scaling here may amplify noise.

**Handling Categorical Data:**

- Encode: Convert categorical features into One-Hot Encoded vectors (dummy variables e.g. for a Color Feature->Is_Red, Is_Blue, Is_Green).
- Impute: Run SVD Imputation. The SVD output will be continuous values (e.g., Is_Red=0.7, Is_Green=0.2, Is_Blue=0.1).
- Decode: For each missing entry, select the category with the highest imputed value (Argmax) as the final prediction.  Because a higher SVD impute value implies a stronger likelihood that the missing value belongs to that category (Red is the winner in our example).
