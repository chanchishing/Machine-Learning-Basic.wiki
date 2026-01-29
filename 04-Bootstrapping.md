##Bootstrapping##

Simulate what would happened with different training data set from population by sample with replacement from one training data set and observe Bootstrap Distribution statistics across bootstrap samples.

If we could repeat our study many times with different datasets from the same population, the bootstrap distribution approximates what we'd see

##Bootstrapping Procedure##

**Step 1**:Start with  original dataset of size n

**Step 2**:Create bootstrap sample:
   - sample n observation with replacement
   - some observations may appear 0 or more times in the bootstrap sample

**Step 3**:Fit model to bootstrap sample

**Step 4**:Record statistics of interest (e.g. accuracy, coefficients)

**Step 5**:Repeat B times (B should be large typical B=1000)

**Step 6**:Analyze distribution of bootstrap statistics collected
