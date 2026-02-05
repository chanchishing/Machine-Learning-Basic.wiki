## Bootstrapping

Simulate what would happened with different training data set from population by sample with replacement from one training data set and observe Bootstrap Distribution statistics across bootstrap samples.  It has been shown that Bootstrapping works without the need of knowing the underlying distribution.

Assuming the original sample is representative of population, If we could repeat our study many times with different datasets (with replacement) from the original sample, the bootstrap distribution approximates what we'd see (e.g. standard errors of estimates, confidence interval, bias correction, model performance).

## Bootstrapping Procedure

**Step 1**:Start with  original dataset of size $n$

**Step 2**:Create bootstrap sample:
   - sample n observation with replacement
   - some observations may appear 0 or more times in the bootstrap sample

**Step 3**:Fit model to bootstrap sample

**Step 4**:Record statistics of interest (e.g. accuracy, coefficients)

**Step 5**:Repeat $B$ times ($B$ should be large typical $B=1000$)

**Step 6**:Analyze distribution of bootstrap statistics collected

## Bootstrap vs Cross-Validation


| Bootstrap                | Cross-validation                   |
|--------------------------|------------------------------------|
| - Estimate uncertainty and variability | - Estimate prediction performance |
| - Uses sampling with replacement | - Uses each data point exactly once across folds |
| - Some data point used multiple times, some may excluded | - All data used for both training and testing |
| - Good for: confidence intervals standard error | - Good for: model selection, performance estimation |

## Bootstrap for Model Performance

We can slightly modify the Bootstrap Procedure of the above to cross-validate model performance

- In Step 3, collect data points that has not been sampled and use them as the test-set (out-of-bag test set).
- In Step 4, evaluate and save down model performance using the out-of-bag test-set
- In Step 6, evaluate overall performance of the $B$ numbers of out-of-bag test-set 

Approx. 36.8% (reciprocal of $e$) of the $n$ number of the sample will be in the out-of-bag test set for each repetition of $B$, if $n$ is large.

For a dataset with $n$ rows. The probability of a row is not drawn in a single draw is $(1-\dfrac{1}{n})$.  In bootstrapping we draw $n$ times with replacement and each  draw is independent, Therefore:

$$\left(1 - \frac{1}{n}\right)^n \to e^{-1} \approx 0.368 \quad \text{as} \quad n \to \infty$$
