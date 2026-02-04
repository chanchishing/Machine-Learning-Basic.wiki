## Why Decision Tree

**Pros:**

- Linear models fit global trend; they struggle with thresholds (sudden change/sharp boundaries) and interactions

- Tree discover thresholds and interactions automatically; they discover readable decision policies and handle nonlinear patterns

- Simple to visualize and explain

**Cons:**

- Tend to overfit, tree grow too deep (tall)

- Instability to small data changes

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

## Cost-Complexity (Weaklest link) Pruning

For a full grown tree $T_0$ we write the Cost-complexity Objective function as below, $\alpha$ is a tuning parameter, which re and we look for a tree where we look for a subtree of $T_0$ with $|T|$ no. of node

$$\min _{T \subseteq T_0} \sum _{m=1}^{|T|}\sum _{i:x_i\in R_{m}}(y_{i}-\widehat{y}_{R_{m}})^{2} + \alpha \cdot |T|$$

where


