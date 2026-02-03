## Why Decision Tree

- Linear models fit global trend; they struggle with thresholds (sudden change/sharp boundaries) and interactions

- Tree discover thresholds and interactions automatically; they discover readable decision policies and handle nonlinear patterns

## Tree-based Regression

- Partition the predictor space into $J$ non-overlapping rectangular (hyper-rectanglar) regions $R_1,R_2,\cdots R_j$

- Predict a constant in each region: $\widehat{y}(x)=\widehat{y}_{R_j}$ for $x \in R_j$
