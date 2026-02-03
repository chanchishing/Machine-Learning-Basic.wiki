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