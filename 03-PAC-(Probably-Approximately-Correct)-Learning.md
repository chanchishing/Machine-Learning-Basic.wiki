### PAC(Probably Approximately Correct) Learning

Since Training data set is random data from Reality, we can never be 100% sure of anything. We can only deal in probabilities.

- Approximately Correct : We want our error to be small (within a margin of $\epsilon$)

- Probably ($1-\delta$) : We want a high probability (confidence) that we fall within that margin of error. We only have a probability of $\delta$ making error

The Goal: We want a formula where we plug in our desired margin of error ($\epsilon$) and the probability ($\delta$) of making that error, could tell us how much data ($n$) we need.

<br>

We have established the Risk gap between of the model we leant form training data set and the theoretical best model is $2 \epsilon$ on global (reality) data as below:

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\epsilon &&  \\
&&                          & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
\end{alignat*}
$$

Suppose our acceptable (target) error is $\epsilon_{t}$, plug in to the above we have:

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\epsilon &&  \\
&&                          & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
\end{alignat*}
$$

$$
\begin{alignat*}{4}
&& 2 \times \epsilon_{gap} &\le \epsilon_{target} && \\ 
&&\epsilon_{gap}           &\le \frac{\epsilon_{target}}{2} && \\
\end{alignat*}
$$


$$ n \ge \frac{C}{(\epsilon_{target})^2} \dots $$

$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) $$
