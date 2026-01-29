### PAC(Probably Approximately Correct) Learning

Since Training data set is random data from Reality, we can never be 100% sure of anything. We can only deal in probabilities.

- Approximately Correct : We want our error to be small (within a margin of $\epsilon_{target}$)

- Probably ($1-\delta$) : We want a high probability (confidence) that we fall within that margin of error. We only have a probability of $\delta$ making error

The Goal: We want a formula where we plug in our desired margin of error ($\epsilon$) and the probability ($\delta$) of making that error, could tell us how much data ($n$) we need.

<br>

Risk Generalisation Theory established the Risk gap between of the model we leant form training data set and the theoretical best model is:

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \\
\end{alignat*}
$$

As we want to achieve a target error not larger than $\epsilon_{target}$, that means we want:

$$R(\widehat{f}_n)-R(f^\*) \le \epsilon_{target}$$

Implying the below must be true for NOT making error bigger than $\epsilon_{target}$:

$$
\begin{alignat*}{4}
&& 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| &\le \epsilon_{target} && \\
\end{alignat*}
$$

Rearrange constant term of the above:

$$
\begin{alignat*}{4}
&& \underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| &\le \dfrac{\epsilon_{target}}{2} && \\
\end{alignat*}
$$

Since we want the Probability of making error greater than $\epsilon_{target}$ not more than $\delta$:


$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) \le \delta$$

The next question is how much data ($n$) we needed to achieve the above ?

It can be shown that **Hoeffding's Inequality** provides an upper bound for a single $f$:

$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) \le 2\cdot exp(-2n\cdot(\dfrac{\epsilon_{target}}{2})^2)$$

If the no. of $f$ in $F$ is finite, say $|F|=M$

$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) \le 2M\cdot exp(-2n\cdot(\dfrac{\epsilon_{target}}{2})^2)$$

However, in machine learning the no. of $f$ in $F$ is often infinite.  **VC Dimension** provided a solution to it.  VC Dimension is defined as the largest number of point that a function class can _"shatter"_.  For example 

- for a $R^d$ Linear Regression, it is $d+1$
- for a polynomial classifier of degree $k$, it is $O(d^k)$
- for a neural networks, it is complex but still finite

For a model With VC Dimension $d$:

$$ P\left( \underset{f \in  F}{\text{sup}} \left| \widehat{R}_n(f) - R(f) \right| \gt \dfrac{\epsilon_{target}}{2}\right) \le 8(2n)^d exp(-\dfrac{n (\dfrac{\epsilon_{target}}{2})^2}{8})$$

Solve for $n$:

$$n \ge \dfrac{C\cdot d \cdot log(\dfrac{1}{\delta})}{\epsilon_{target}^2}$$

Big $O$ of $n$ is

$$O(n)=\left(\dfrac{d \cdot log(\dfrac{1}{\delta})}{\epsilon_{target}^2}\right)$$

Where $C$ is a constant and:
- $n~\propto~\dfrac{1}{\epsilon_{target}^2}$, improve in accuracy (smaller $\epsilon_{target}$) requires quadratic increase in sample size

- $n~\propto~log(\dfrac{1}{\delta})$, improve in certainty (smaller $\delta$) requires logarithmic increase in sample size 

- $n~\propto~d$, increase in model VC complexity (bigger $d$) requires linear increase in sample size (Note $d$ itself is NOT increase linearly from linear model to polynomial model)