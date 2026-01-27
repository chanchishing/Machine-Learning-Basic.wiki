### PAC(Probably Approximately Correct) Learning

Since Training data set is random data from Reality, we can never be 100% sure of anything. We can only deal in probabilities.

- Approximately Correct : We want our error to be small (within a margin of $\epsilon$)

- Probably ($1-\delta$) : We want a high probability (confidence) that we fall within that margin of error. We only have a probability of $\delta$ making error

The Goal: We want a formula where we plug in our desired margin of error ($\epsilon$) and the probability ($\delta$) of making that error, could tell us how much data ($n$) we need.