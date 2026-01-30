## Overfiting

In general, we fit regression by minimizing training error of the Loss function

$$\underset{\beta}{\text{min}} \sum_{i=1}^n(y_i=x_i^T\beta)^2$$

Model may fit training data too closely and couldn't generalize well for new data especially when the modelling function is complex and/or number of feature ($p$) is large.

## Regularization 

The key idea of regularization is to add a penalty function that would growth with $\beta$ so the drop in loss with increase in model complexity will be counterweight by the growth of penalty function.  The general form of regularization is:

$$\underset{\beta}{\text{min}} \underbrace{\sum_{i=1}^n(y_i=x_i^T\beta)^2}_{Loss} + \underbrace{\lambda \cdot Penalty(\beta)}_{Regularization}$$

where $\lambda \gt 0$ control the strength of penalty, when $\lambda$ is zero there is no regularization penalty.


## Types of Regularization

- **L1 Reglarization(Lasso)**: Sum of absolute value of parameter

$$Penalty(\beta)=\sum_{j=1}^p \left| \beta_j \right|$$

- **L2 Reglarization(Ridge)**: Sum of square of parameter

$$Penalty(\beta)=\sum_{j=1}^p \beta_j^2 $$

- **Elastic Net**: Combination of L1 and L2 controlled by a weight $\alpha$

$$Penalty(\beta)=\alpha\sum_{j=1}^p \left| \beta_j \right|+(1-\alpha)\sum_{j=1}^p  \beta_j^2 $$

For L1 Regularization if we increase the strength ($\lambda$) of regularization gradually, parameters will get smaller and smaller and shrink to zero, if a parameter reach zero it means the corresponding feature has no effect on the model.  Literally L1 is also a feature selection mechanism.

On the other hand, for L2 Regularization, since it is based on a square function, parameter will not reach exact zero.  No feature is removed from the model. 

## Collinearity and Regularization

First recognize in standard Ordinary Least Squares (OLS) regression, collinearity causes coefficient estimates to become highly unstable with high variance. A small change in the data can drastically flip the magnitude or sign of the coefficients.

**L2 (Ridge) ** - When two features are highly correlated, Ridge regression spreads the coefficient weight equally between them. It tends to shrink the coefficients of correlated predictors toward each other.   It retains all features but reduces their magnitude. It is excellent for prediction when all correlated variables contribute partially to the outcome, but it does not perform feature selection.

**L1 (Lasso) ** - When two features are highly correlated, Lasso will arbitrarily select one of them and shrink the coefficient of the other to zero.  Which variable gets selected and which gets dropped can change randomly due to slight changes in the data or noise.

**Elastic Net ** - Linearly combines the L1 and L2 penalties.  The L2 part of the penalty stabilizes the coefficients (like Ridge), forcing highly correlated features to have similar coefficients. Meanwhile, the L1 part allows for sparsity.  Instead of picking one variable and dropping the rest (Lasso), Elastic Net selects groups of correlated variables together. It will either keep the whole cluster of correlated features or drop them all if the group is irrelevant.  It overcomes the instability of Lasso while still offering feature selection.

## Data-preparation for Regularization

Feature **SHALL** be scaled before applying regularization so they are in the same scale. It is because the parameters are squared and/or sum and then the regularization parameter is applied to the sum. regularization penalties are sensitive to the magnitude of coefficients, which are directly tied to the scale of the features.  If features are not scaled, regularization will unfairly punish the wrong variables.   Lasso creates sparse models (feature selection), but in the presence of collinearity, it can be misleading because it discards variables that might actually be physically important.


