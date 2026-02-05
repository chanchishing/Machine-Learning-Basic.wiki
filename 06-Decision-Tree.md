## Why Decision Tree

**Pros:**

- Linear models fit global trend; they struggle with thresholds (sudden change/sharp boundaries) and interactions

- Tree discover thresholds and interactions automatically; they discover readable decision policies and handle nonlinear patterns

- Simple to visualize and explain

**Cons:**

- Tend to overfit, tree grow too deep (tall), meaning high variance

- Instability to small data changes, meaning high variance

## Tree-based Regression

- Partition the predictor space into $J$ non-overlapping rectangular (hyper-rectanglar) regions $R_1,R_2,\cdots R_j$

- Predict a constant in each region: $\widehat{y}(x)=\widehat{y}_{R_j}$ for $x \in R_j$

$$\text{arg }\underset{R_1,\cdots R_j}{\text{min}} \sum_{j=1}^J \sum_{i \in R_j}(y_i -\widehat{y}_{R_j})^2 $$

&emsp; $\widehat{y}_{R_j}$ is the mean response of training points that fall in $R_j$, however this is computationally too complex to solve exactly.

### Greedy Residual Sum of Squares (RSS)

Since solving for all regions simultaneously is computationally infeasible, the Greedy RSS  algorithm (aka Recursive Binary Splitting) simplifies the problem by making the best possible choice (the local optimum) at each individual step in creating child node.

At each node, the algorithm iterates through: 
- Every predictor $(X_{1},X_{2},\dots ,X_{p})$
- Every possible split point ($s$) for each predictor.

It selects the specific pair $(j,s)$ that minimizes the sum of the RSS in the resulting two regions $R_L$ and $R_R$ (left and right child node of tree) among all possible $(j,s)$-pairs:

$$\min _{j,s}\left[\sum _{i\in R_{L}(j,s)}(y_{i}-\widehat{y}_{R_{L}})^{2}+\sum _{i\in R_{R}(j,s)}(y_{i}-\widehat{y}_{R_{R}})^{2}\right]$$

The $(j,s)$ pair refers to the specific feature or predictor variable $(X_{j})$ selected from  dataset (e.g., Age, Income, Temperature).  $s$ is the feature value along that feature-axis where the cut occurs.

This recursive process continues until a stopping criterion is met (e.g., a maximum depth is reached, or the number of observations in a leaf is too small). The final result is a set of $J$ hyper-rectangles that partition the feature space, where the prediction $\widehat{y}_{R_j}$ is indeed the mean of the points inside.

<br>

_**Decision Tree Classification** using Greedy Entropy/Gini notes can be found [here](https://github.com/chanchishing/Data-Mining-Methods/wiki/Module-2-%E2%80%90-Classification#decision-tree-induction)_


## Overfitting and Tree Pruning

- If we split nodes until leaves have 1 sample, $\text{Rraining error} \rightarrow 0$ but test error will increase as the model learnt all the noise from the training dataset.

- Tree depth has a clear impact on training vs test error, we need to control tree depth (Tree Pruning)

- **Pre-pruning**: specify pruning criteria before tree is built (e.g. specifying max depth, min samples leaf, min samples split)

- **Post-pruning**: Grow the full/large tree, then prune via cost-complexity

## Cost-Complexity (Weakest link) Pruning

### Cost-Complexity Measure

For a full grown tree $T_0$ we minimize the Cost-complexity Objective function as below.  We try look for a subtree in **all** subtrees of $T_0$ that has the minimal sum of RSS and no. of leave nodes ($|T|$) under the influence of a tuning parameter $\alpha$ (if $alpha$ is zero, the cost complexity is the same as RSS).

$$\min _{T \subseteq T_0} \sum _{m=1}^{|T|}\sum _{i:x_i\in R_{m}}(y_{i}-\widehat{y}_{R_{m}})^{2} + \alpha \cdot |T|$$

The above formula all subtrees of $T_0$ is searched $T\subseteq T_{0}$, however the number of possible subtrees can be astronomically large. In practice, we don't check every single one. Instead, a strategy called **Weakest Link Pruning**, it identifies a sequence of "best" subtrees by collapsing nodes that provide the least improvement to the model relative to their complexity:

### Finding the Weakest Link
1. We write the cost-complexity function above as $R_{\alpha}(T)$, where $R(T)$ is the RSS for regression (or other applicable performance metrics)

$$R_\alpha(T) = R(T) + \alpha |T|$$

2. For any internal node $t$, we want to decide if we should prune the subtree $T_t$ (the branches below $t$) and turn $t$ into a leaf node.

- If we **keep** the subtree $T_t$, the cost-complexity of that local section is:

    $$R_\alpha(T_t) = R(T_t) + \alpha |T_t|$$

- If we **prune** the subtree and turn $t$ into a single leaf, the cost-complexity is:

    $$R_\alpha(\{t\}) = R(t) + \alpha(1)$$

    As we increase $\alpha$ from zero, there will be a specific point where the cost of keeping the subtree equals the cost of pruning it. We find this by setting the two equations equal:

    $$R(t) + \alpha = R(T_t) + \alpha |T_t|$$

    Solving for $\alpha$ gives us the **Weakest Link Metric**, denoted as $g(t)$:

    $$g(t) = \frac{R(t) - R(T_t)}{|T_t| - 1}$$

    $g(t)$ represents the "error reduction per leaf." The node with the **smallest** $g(t)$ is considered the **"weakest link"** because it contributes the least to the overall accuracy of the tree per unit of complexity.

### The Weakest Link Algorithm

1. **Grow a Large Tree ($T_0$):** Grow the tree to its maximum depth until a stopping criterion is met
2.  **Calculate $g(t)$:** For every internal node in the tree, calculate the $g(t)$ value.
3.  **Prune the Weakest Link:** Find the node $t$ with the smallest $g(t)$. Prune its children, turning $t$ into a leaf.
4.  **Iterate:** Repeat the process on the new, smaller tree. This produces a sequence of subtrees $T_0 > T_1 > T_2 > ... > T_{root}$.
5.  **Cross-Validation:** Use $K$-fold cross-validation to evaluate the error of each subtree in the sequence. Pick the $\alpha$ (and its corresponding tree) that minimizes the cross-validated error.