## Boosting - Gradient Boosting as example

1. Boosting is an ensemble learning meta-algorithm that converts a set of weak learners into a strong learner.  

  The final model $\^{f}_{M}(x)$ is (**additive**) a weighted sum of $M$ simple learners.

$$\hat{f}_M(x) = \sum_{m=0}^{M} \gamma_m h_m(x)$$
 
$~~~~~~~~~h_{m}(x)$: The "weak" or "simple" learner (e.g., a shallow decision tree) added at step $m$.

$~~~~~~~~~\gamma _{m}$: The weight or "step size" assigned to that specific learner.

$~~~~~~~~~M$: The total number of iterations or models in the ensemble. 

2. Unlike some models that solve for all parameters at once, Boosting is "stagewise." It finds the best next step without changing what was already built. 

$$(h_m, \gamma_m) = \underset{h \in \mathcal{H}, \gamma \in \mathbb{R}}{\text{argmin}}~\sum\limits_{i=1}^n L(y_i,~\hat{f}_{m-1}(x_i) + \gamma ~h(x_i))$$


$~~~~~~~~~\hat{f}_{m-1}(x_i)$: The ensemble's prediction from all **previous** steps (which is kept fixed).

$~~~~~~~~~\gamma ~h(x_{i})$: The new addition we are trying to optimize.

$~~~~~~~~~L(\dots )$: The loss function we want to minimize (e.g., how far off our total prediction is from the truth $y_{i}$) 

$~~~~~~~~~h_m, \gamma_m$: the solution of $m$-th step that optimized (minimized) the sum of loss function $L(\dots )$ for all data points

3. Solving $(h_m, \gamma_m)$ directly of the above is is computationally difficult for many loss functions.  To solve this we look at the problem as standard optimization using **Gradient Descent** to minimize $L(\theta)$, we move parameter  $\theta$ in the  direction of the negative gradient $-\nabla L(\theta)$ treating $\hat{f}(x)$ is the parameter we want to optimize.


<ul><ul>
For the case that $L()$ is Squared Error, it is convenient to define the loss with a $\dfrac{1} {2}$ factor,  for data point $i$ the loss is:
</ul></ul>

$$
\begin{alignat*}{4}
&& L(y_i, \hat{y}) & = \dfrac{1}{2}(y_i - \hat{y})^2 && \text{Note: $y_i$ is the truth, it is constant} \\
\end{alignat*}
$$


$$
\begin{alignat*}{4}
&& \frac{\partial}{\partial \hat{y}} L(y_i, \hat{y}) & = \frac{\partial}{\partial \hat{y}} \left(\dfrac{1}{2}(y_i - \hat{y})^2 \right) && \text{take partial derivative}  \\
&& &=2\cdot \dfrac{1}{2}(y_i - \hat{y}) \cdot \frac{\partial}{\partial \hat{y}}(y_i - \hat{y}) && \text{chain rule}\\
&& &=-(y_i - \hat{y}) &&\text{note: $(y_i - \hat{y})$ is residual, let's denote it as $r_i$}\\
&& &=-r_i &&\\
\end{alignat*}
$$

<ul><ul>
Therefore, the <b>Negative Gradient</b> of $L()$ at step $m$ is 
</ul></ul>

$$
\begin{alignat*}{4}
&& r_i^{(m)} &= - \left. \frac{\partial L(y_i, \hat{y})}{\partial \hat{y}} \right|_{\hat{y} = \hat{f}_{m-1}(x_i)} && \text{note: $r_i^{(m)}$ denotes $r_i$ at $m$-th iteration of $M$ not to the power of $m$}\\
&&           &= y_i - \hat{f}_{m-1}(x_i) &&\\
\end{alignat*}
$$

<ul><ul>
In general For any differentiable Loss Function $L$, the "pseudo-residual" is defined as the negative gradient of the loss with respect to the prediction.  We are literally "boosting" the model by adding the negative gradient at every step.  
</ul></ul>

$$ r_i^{(m)} = - \left[ \frac{\partial L(y_i, \hat{y})}{\partial \hat{y}} \right]_{\hat{y} = \hat{f}_{m-1}(x_i)} $$

4. After getting $r_i^{(m)}$ of the $m$-th step, we solve for the learner, $h_m$, and weight, $\gamma_m$, as follow:

<ul><ul>
We fit a regression model (e.g., a tree) to the residuals. We want $h_m(x)$ to approximate the direction of the gradient.
</ul></ul>

$$
\begin{alignat*}{4}
&& h_m &= \underset{h \in \mathcal{H}}{\text{argmin}} \sum_{i=1}^{n} (r_i^{(m)} - h(x_i))^2 && \\
&&     &= \underset{h \in \mathcal{H}}{\text{argmin}} \sum_{i=1}^{n} (\hat{f}_{m-1}(x_i) - h(x_i))^2 && \text{plug in $r_i^{(m)}$ for Squared Error Loss}\\
\end{alignat*}
$$


<ul><ul>
Now that the direction $h_m$ is fixed, we find $\gamma_m$ by plugging in $h_m$ to minimize the *original* loss function in 2. above:
</ul></ul>


$$ \gamma_m = \underset{\gamma}{\text{argmin}} \sum_{i=1}^{n} L\left(y_i, \hat{f}_{m-1}(x_i) + \gamma h_m(x_i)\right) $$



## Stochastic Gradient Boosting (SGB)
**The Foundation (Gradient Boosting)**: The base of SGB remains a sequential process where each new tree is built to correct the errors (residuals) of the previous ones.

**The "Bagging" Element (Row Subsampling)**: Similar to bagging, SGB selects a random subset of rows for each iteration. (Note: Some SGB implementation provide option to sample with or without replacement)

**"Random Forest" Element (Column Subsampling)**: To further reduce correlation between bagging sample, SGB can also select a random subset of features (columns) for each tree or even each split.


## Interpreting Ensemble Models

### Partial Dependence Plot (PDP)

Partial Dependence Plots (PDP) are a global method used to understand the relationship between a set of target features and the predicted outcome by access the marginal effect of a (set of) feature on predictions by averaging over features.  PDP can be applied on different type of ML models.  For a **trained predictor** $\hat{f}$ and feature subset $S$ with complement feature subset of $C$. PDP of $S$ is defined as:

$$PDP_S(x_s)=E_{X_c}\left[\hat{f}(x_S,X_C)\right]$$

In the PDP plot, we hold $X_C$ the same and see how the expectation $E_{X_C}$ change for different value of $x_S$ for the trained predictor


### Individual Conditional Expectation (ICE)

Individual Conditional Expectation (ICE) shows the effect of $x_s$ for a single instance while holding other feature fixed at that  instance's values

$$ICE_i(x_s)=\hat{f}(x_S,X_{iC})$$

**Interpretation**:If all ICE are nearly parallel, it suggest a stable (global) PDP; if ICE are crossing or widely  varying slopes, it indicates there is interactions/heterogeneity.
