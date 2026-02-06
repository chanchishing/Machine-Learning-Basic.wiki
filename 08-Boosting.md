## Boosting - Gradient Boosting as example

- Boosting is an ensemble learning meta-algorithm that converts a set of weak learners into a strong learner.  

  The final model $\^{f}_{M}(x)$ is (**additive**) a weighted sum of $M$ simple learners.

$$\hat{f}_M(x) = \sum_{m=0}^{M} \gamma_m h_m(x)$$
 
$~~~~~~~~~h_{m}(x)$: The "weak" or "simple" learner (e.g., a shallow decision tree) added at step $m$.

$~~~~~~~~~\gamma _{m}$: The weight or "step size" assigned to that specific learner.

$~~~~~~~~~M$: The total number of iterations or models in the ensemble. 

- Unlike some models that solve for all parameters at once, Boosting is "stagewise." It finds the best next step without changing what was already built. 

$$(h_m, \gamma_m) = \underset{h \in \mathcal{H}, \gamma \in \mathbb{R}}{\text{argmin}}~\sum\limits_{i=1}^n L(y_i,~\hat{f}_{m-1}(x_i) + \gamma ~h(x_i))$$


$~~~~~~~~~\hat{f}_{m-1}(x_i)$: The ensemble's prediction from all **previous** steps (which is kept fixed).

$~~~~~~~~~\gamma ~h(x_{i})$: The new addition we are trying to optimize.

$~~~~~~~~~L(\dots )$: The loss function we want to minimize (e.g., how far off our total prediction is from the truth $y_{i}$) 

$~~~~~~~~~h_m, \gamma_m$: the solution of $m$-th step that optimized (minimized) the sum of loss function $L(\dots )$ for all data points

- Solving $(h_m, \gamma_m)$ directly of the above is is computationally difficult for many loss functions.  To solve this we look at the problem as standard optimization using **Gradient Descent** to minimize $L(\theta)$, we move parameter  $\theta$ in the  direction of the negative gradient $-\nabla L(\theta)$ treating $\hat{f}(x)$ is the parameter we want to optimize.

  - we calculate the  gradient of the Loss with respect tothe  current prediction

  - we train the new learner $h_m(x)$ to approximate the negative gradient

- For the case that $L()$ is Squared Error, it is convenient to define the loss with a $\dfrac{1} {2}$ factor,  for data point $i$ the loss is:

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







