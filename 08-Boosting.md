## Boosting

- Boosting is an ensemble learning meta-algorithm that converts a set of weak learners into a strong learner.  

    The final model $\^{f}_{M}(x)$ is (**additive**) a weighted sum of $M$ simple learners.

    $$\hat{f}_M(x) = \sum_{m=0}^{M} \gamma_m h_m(x)$$

    $h_{m}(x)$: The "weak" or "simple" learner (e.g., a shallow decision tree) added at step $m$.

    $\gamma _{m}$: The weight or "step size" assigned to that specific learner.

    $M$: The total number of iterations or models in the ensemble. 

- Unlike some models that solve for all parameters at once, Boosting is "stagewise." It finds the best next step without changing what was already built. 

    $$(h_m, \gamma_m) = \arg \min_{h \in \mathcal{H}, \gamma \in \mathbb{R}} \sum_{i=1}^n L(y_i, \hat{f}_{m-1}(x_i) + \gamma h(x_i))$$

    $$(h_m, \gamma_m) = \underset{h \in \mathcal{H}, \gamma \in \mathbb{R}}{\text{argmin}} \sum\limits_{i=1}^n L(y_i, \hat{f}_{m-1}(x_i) + \gamma h(x_i))$$

    $$\text{arg }\underset{R_1,\cdots R_j}{\text{min}} \sum_{j=1}^J \sum_{i \in R_j}(y_i -\widehat{y}_{R_j})^2 $$

 