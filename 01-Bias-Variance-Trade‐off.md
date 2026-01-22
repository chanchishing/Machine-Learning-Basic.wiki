## Derivation of Bias-Variance Tradeoff 

### 1 Setup

Assume there is a true underlying relationship between an input $x$ and a target $y$ defined as:

$$ y = f(x) + \epsilon $$

Where: 
- $f(x)$ is the true deterministic function.
- $\epsilon$ is the irreducible error (noise) with mean zero and variance $\sigma^2$

  - $E[\epsilon]=0$
  - $Var(\epsilon)=E[\epsilon^2] - (E[\epsilon])^2=\sigma^2$
    
We train a model $\widehat{f}(x)$ on a dataset $D$. Because the dataset $D$ is drawn randomly from a population, our prediction $\widehat{f}(x)$ is a random variable.

### 2 Objective

Calculate the **Expected Mean Squared Error (MSE) of our model for a new data point $x$. (Since $x$ is a single data point Expected Mean Squared Error is same as Expected Squared Error).

$$ Error(x) = E\left[ (y - \hat{f}(x))^2 \right] $$

