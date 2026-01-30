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

## Data-preparation for Regularization

Feature **SHALL** scaled before applying regularization so they are in the same scale. It is because the parameters are squared and/or sum and then the regularization parameter is applied to the sum. regularization penalties are sensitive to the magnitude of coefficients, which are directly tied to the scale of the features.  If features are not scaled, regularization will unfairly punish the wrong variables.


