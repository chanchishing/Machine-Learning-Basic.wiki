## Overfiting

In general, we fit regression by minimizing training error of the Loss function

$$\underset{\beta}{\text{min}} \sum_{i=1}^n(y_i=x_i^T\beta)^2$$

Model may fit training data too closely and couldn't generalize well for new data especially when the modelling function is complex and/or number of feature ($p$) is large.

## Regularization 

The key idea of regularization is to add penalty as a function of model parameter to penalize  model complexity.  The general form of regularization is:

$$\underset{\beta}{\text{min}} \underbrace{\sum_{i=1}^n(y_i=x_i^T\beta)^2}_{Loss} + \underbrace{\lambda \cdot Penalty(\beta)}_{Regularization}$$

where $\lambda \gt 0$ control the strength of penalty, when $\lambda$ is zero there is no regularization penalty.


## Types of Regularization

- **L1 Reglarization(Lasso)**: Sum of absolute value of parameter

$$Penalty(\beta)=\sum_{j=1}^p \left| \beta_j \right|$$

- **L2 Reglarization(Ridge)**: Sum of square of parameter

$$Penalty(\beta)=\sum_{j=1}^p \beta_j^2 $$

- **Elastic Net**: Combination of L1 and L2 controlled by a weight $\alpha$

$$Penalty(\beta)=\alpha\sum_{j=1}^p \left| \beta_j \right|+(1-\alpha)\sum_{j=1}^p  \beta_j^2 $$


$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
\end{alignat*}
$$
