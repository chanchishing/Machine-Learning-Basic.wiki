## Boosting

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

- For the case $L()$ is Squared Error

$$
\begin{alignat*}{4}
&& L(y, \hat{y}) & = (y - \hat{y})^2 && \text{Note: $y$ is the truth, it is constant} \\
\end{alignat*}
$$


$$
\begin{alignat*}{4}
&& \frac{\partial}{\partial \hat{y}} L(y, \hat{y}) & = \frac{\partial}{\partial \hat{y}} \left((y - \hat{y})^2 \right) && \text{take partial derivative}  \\
\end{alignat*}
$$



$$ \frac{\partial}{\partial \hat{y}} L(y, \hat{y}) = \frac{\partial}{\partial \hat{y}} \left((y - \hat{y})^2 \right) $$
$$ = 2(y_i - \hat{y}) \cdot \frac{\partial}{\partial \hat{y}}(y_i - \hat{y})$$
$$ = -2(y_i - \hat{y})$$

$$
\begin{alignat*}{4}
&& Var\left(\hat{f}_{bag}(x)\right) & = Var \left(\dfrac{1}{B} \sum_{b=1}^{B} f_b(x)\right) && \text{plug in the definition of $\hat{f}_{bag}(x)$} \\
\end{alignat*}
$$



### The Negative Gradient as a Residual
For a squared error loss function $L(y, \hat{y}) = (y - \hat{y})^2$, the negative gradient is calculated as:

$$r_i^{(m)} = -\left[ \frac{\partial L(y_i, \hat{y})}{\partial \hat{y}} \right]_{\hat{y} = \hat{f}_{m-1}(x_i)} = y_i - \hat{f}_{m-1}(x_i)$$

**Key Takeaways:**
* **Optimization:** We treat the current predictions $\hat{f}_{m-1}(x_i)$ as parameters to be updated.
* **Direction:** The negative gradient tells us which way to "nudge" the prediction to decrease loss.
* **Generality:** While it equals the simple residual for squared error, this formula allows us to derive boosting steps for other losses (like Log-Loss for classification).

Starting with Squared Error Loss:
$$L(y_i, \hat{y}) = (y_i - \hat{y})^2$$

Applying the Chain Rule:
$$\frac{\partial L}{\partial \hat{y}} = 2(y_i - \hat{y}) \cdot \frac{\partial}{\partial \hat{y}}(y_i - \hat{y})$$
$$\frac{\partial L}{\partial \hat{y}} = -2(y_i - \hat{y})$$

The negative gradient (pseudo-residual) is:
$$r_i^{(m)} = - \frac{\partial L}{\partial \hat{y}} = 2(y_i - \hat{y})$$

After dropping the constant factor 2 (which is absorbed by the learning rate):
$$r_i^{(m)} \approx y_i - \hat{y}$$

