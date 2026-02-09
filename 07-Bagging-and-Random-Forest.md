## Wisdom of the Crowd

"Wisdom of the Crowd" suggests that a collection of weak learners (models that perform slightly better than random chance) can be combined to form a strong learner

For this to work, two conditions must be met:
- Diversity: The individual models must make different types of errors.
- Independence: The learns are independent to each other (In Practice/Approximation, the less correlated produce the better result).

## Bagging

**Bagging** (short for **Bootstrap Aggregating**) is a technique that reduces the variance of an algorithm (like a deep Decision Tree) by training multiple versions of it and combining their results.  Bagging implements this "Wisdom" by transforming individual models into a "crowd" of experts

Bagging consists of two main steps:

**Bootstrapping:** Creating many random subsets of your data by sampling with replacement. This means some data points appear multiple times in a subset, while others are left out.

**Aggregating:** Training a separate model on each of these subsets and then combining their predictions.
For Classification: Use Majority Voting (the "most popular" class wins).
For Regression: Use Averaging (the mean of all predictions).

### Bagging can produce better performance than a single  predictor because:

**Diversity (via Bootstrapping)**: A wise crowd must be diverse to avoid groupthink. By training each model on a slightly different "bootstrap" version of the data, we ensure each model sees a unique perspective.

**Canceling Noise**: Every individual expert (model) has their own "noise" or errors. When you average them, the high guesses and low guesses cancel each other out, leaving only the "true" underlying signal.

**Stability**: While one "expert" might be overly sensitive to a specific outlier in the data, the crowd as a whole remains stable because most members didn't even see that outlier during their training.

When aggregating $B$ independent learners $f_{b}(x)$, we average out the result of each individual learner:

$$\hat{f}_{bag}(x) = \frac{1}{B} \sum_{b=1}^{B} f_b(x)$$

By the Law of Large Numbers (LLN), increasing the number of learner $B$, $\hat{f}_{bag}(x)$ will converge to the expectation of the learners $E[f(x)]$.  However, note if $f(x)$ is biased when compare to the true value, $E[f(x)]$ is also biased.  

Assuming Independency, it can be shown that the variance of the average prediction is significantly lower than that of a single learner.  Assume the variance of variance of all $f(x)$ is $\sigma^2$. The variance of Bagging result is 

$$
\begin{alignat*}{4}
&& Var\left(\hat{f}_{bag}(x)\right) & = Var \left(\dfrac{1}{B} \sum_{b=1}^{B} f_b(x)\right) && \text{plug in the definition of $\hat{f}_{bag}(x)$} \\
&&  & = \dfrac{1}{B^2}~Var \left( \sum_{b=1}^{B} f_b(x)\right) && \because Var(cA)=c^2Var(A) \text{variance of scaler multiple of random variable} \\
&&  & = \dfrac{1}{B^2}~B \sigma^2 && \because \text{assume variance of all $f(x)$ is $\sigma^2$ and $f(x)$ are independent} \\
&&  & = \dfrac{\sigma^2}{B} && \text{variance of Bagging result decrease if $B$ increase} \\
\end{alignat*}
$$

## Problem of Bagging - Correlated Bootstrap Sample

The effect of variance decrease of Bagging rely on the assumption that learners are independent.  However, because every bootstrap sample is drawn from the same fixed training set , the resulting models are not fully independent. They share many of the same observations, which leads to positive correlation coefficient (\(\rho >0\)) between their predictions.

If we assume each learner has variance $\sigma ^{2}$ and the correlation between any two learners is $\rho$, the variance of Bagging is found to be:

$$\text{Var}(\hat{f}_{bag}) = \rho \sigma^2 + \frac{1-\rho}{B} \sigma^2$$

- Term 1 $(\rho \sigma ^{2})$: is the variance due to model similarity floor, the floor disappears if $\rho=0$.

- Term 2 $(\frac{1-\rho }{B}\sigma ^{2})$: is the variance that shrinks as we add more learners $B$ and the effect of $B$ decrease as $\rho$ increase. 

## Random Forest - trying to resolve Correlation Problem of Bagging

In a standard Bagged Decision Tree, the algorithm looks at **every available feature** to find the best split. If one feature is a very strong predictor, almost every tree from each Bootstrap sample will choose that same feature for the top split. This makes the trees of each Bootstrap sample look very similar, resulting in a high correlation coefficient $\rho$.

Random Forest changes this with a technique called **Feature Bagging** (or the Random Subspace Method): 

- For the tree of each Bootstrap sample, and for every single split within that tree, the algorithm randomly selects a subset of $m$ predictors from the total $p$ available predictors. 
- The algorithm is only allowed to choose the best split from that subset of $m$ features for that split.

By forcing trees to ignore the strongest predictor occasionally, it pushes the trees to find other patterns they would have otherwise ignored.

- Increased Diversity: Trees become "specialists" in different feature sets.

- Lower Correlation $\rho$: Because the trees are built using different variables, their predictions are less likely to be identical.

- Lower Variance Floor: As the variance of the Bagging is $\rho \sigma ^{2}+\frac{1-\rho }{B}\sigma ^{2}$. By reducing $\rho$, Random Forest lowers the "floor" $\rho \sigma ^{2}$, allowing the the algorithm to achieve lower variance than simple Bagging.

## Feature Importance - Tree Algorithms (Mean Decrease Impurity MDI)

Mean Decrease Impurity (MDI) is a method for determining feature importance in tree-based algorithms.  The importance of feature $j$ based on how much it decreases the "impurity" (randomness) of the data at each split: 

$$\Delta I(t, j) = n_t I(t) - n_L I(L) - n_R I(R)$$

- $\Delta I(t,j)$: The weighted impurity decrease at node $t$ for feature $j$.
- $n_{t}$: Number of samples reaching the current node.
- $I(t)$: Current impurity (e.g., Gini for classification or MSE for regression).
- $n_{L},n_{R}$: Number of samples sent to the left and right child nodes.
- $I(L),I(R)$: Impurity of the resulting child nodes. 

**Steps of calculating MDI**

1. **Accumulate**: For a single tree, sum up all $\Delta I(t,j)$ values for every node $t$ where feature $j$ was used for a split.

2. **Average**: In an ensemble (like a Random Forest), calculate the average of these accumulated decreases across all trees.

3. **Normalize**: Scale the final values so they are non-negative and sum to 1, providing a relative ranking of all features

In general, a larger MDI represents a greater total reduction in impurity across the ensemble, it indicates the feature is more important.  [Note: If a model overfits (e.g. features with many unique values are included), MDI will overestimates the importance of these features]

### Stochastic Gradient Boosting (SGB)
**The Foundation (Gradient Boosting)**: The base of SGB remains a sequential process where each new tree is built to correct the errors (residuals) of the previous ones.

**The "Bagging" Element (Row Subsampling)**: Similar to bagging, SGB selects a random subset of rows for each iteration. (Note: Some SGB implementation provide option to sample with or without replacement)

**"Random Forest" Element (Column Subsampling)**: To further reduce correlation between bagging sample, SGB can also select a random subset of features (columns) for each tree or even each split.