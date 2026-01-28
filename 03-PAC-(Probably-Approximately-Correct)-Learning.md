### PAC(Probably Approximately Correct) Learning

Since Training data set is random data from Reality, we can never be 100% sure of anything. We can only deal in probabilities.

- Approximately Correct : We want our error to be small (within a margin of $\epsilon_{target}$)

- Probably ($1-\delta$) : We want a high probability (confidence) that we fall within that margin of error. We only have a probability of $\delta$ making error

The Goal: We want a formula where we plug in our desired margin of error ($\epsilon$) and the probability ($\delta$) of making that error, could tell us how much data ($n$) we need.

<br>

We have established the Risk gap between of the model we leant form training data set and the theoretical best model is $2 \epsilon$ on global (reality) data as below:

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\epsilon &&  \\
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \because \epsilon = \underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)|\\
\end{alignat*}
$$

As we want to achieve a target error of $\epsilon_{target}$, then:

$$R(\widehat{f}_n)-R(f^\*)=\epsilon_{target}$$

$$
\begin{alignat*}{4}
&& \epsilon_{target}             & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
&& \dfrac\{\epsilon_{target}}{2} & \le \underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
\end{alignat*}
$$




$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) $$
