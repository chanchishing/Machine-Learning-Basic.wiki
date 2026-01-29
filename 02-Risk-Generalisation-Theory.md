### Generalisation of Risk

**Symbol Conventions**

<table>
	<thead>
		<tr>
			<th>Symbol</th>
			<th>Name</th>
			<th>Meaning</th>
			<th>Availability</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>$f$</td>
			<td>Candidate Function</td>
			<td>Any arbitrary function inside your hypothesis class (e.g., any specific line).</td>
			<td>Available</td>
		</tr>
		<tr>
			<td>$\hat{f}_n$</td>
			<td><strong>The Learned Function</strong></td>
			<td>The specific function your algorithm picked because it minimized error on the $ n $ training samples.</td>
			<td><strong>Available</strong> (This is your model)</td>
		</tr>
		<tr>
			<td>$f^*$</td>
			<td>Best-in-Class Function</td>
			<td>The theoretical best possible function inside your chosen class (ignoring noise).</td>
			<td>Unknown (Theoretical)</td>
		</tr>
		<tr>
			<td>$f_{\text{Bayes}}$</td>
			<td>Bayes Optimal Predictor</td>
			<td>The absolute truth of the universe. Not limited by your model choice.</td>
			<td>Unknown (Theoretical)</td>
		</tr>
	</tbody>
</table>

<br>

<table>
	<thead>
		<tr>
			<th>Symbol</th>
			<th>Name</th>
			<th>Formula</th>
			<th>Meaning</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>$R(f)$</td>
			<td><strong>True Risk</strong></td>
			<td>$\mathbb{E}_{(X,Y)}[L(Y, f(X))]$</td>
			<td>The average error over the <strong>entire universe</strong> (infinite data).</td>
		</tr>
		<tr>
			<td>$\hat{R}_n(f)$</td>
			<td><strong>Empirical Risk</strong></td>
			<td>$\frac{1}{n}\sum_{i=1}^n L(y_i, f(x_i))$</td>
			<td>The average error over your <strong>finite training set</strong> of size $n$.</td>
		</tr>
	</tbody>
</table>

<br>

<table>
	<thead>
		<tr>
			<th>Symbol</th>
			<th>Plain English Name</th>
			<th>What does it represent?</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>$\hat{R}_n(\hat{f}_n)$</td>
			<td><strong>Training Error</strong></td>
			<td><strong>Your Dashboard Score.</strong> The error rate calculated by your code at the end of training. It is usually optimistically low (biased).</td>
		</tr>
		<tr>
			<td>$R(\hat{f}_n)$</td>
			<td><strong>Generalization Error</strong></td>
			<td><strong>The Reality Check.</strong> How well your trained model actually works in the real world. This is what we want to minimize.</td>
		</tr>
		<tr>
			<td>$R(f^*)$</td>
			<td>Approximation Error (Bias)</td>
			<td><strong>The Limit of the Class.</strong> The best score a model of this type (e.g., Linear) could ever possibly achieve.</td>
		</tr>
		<tr>
			<td>$\hat{R}_n(f^*)$</td>
			<td>Ideal's Training Score</td>
			<td>If the "Best-in-Class" function took your practice test, this is what it would score. (Note: $ \hat{f}_n$ often beats this score by overfitting/memorizing noise).</td>
		</tr>
	</tbody>
</table>

**Intitution**


Let's define $\epsilon$ as the largest difference of risk(error) for the worst function within the function class learn from training set applying to the reality (Universe) using the above symbol convention i.e.

$$ \epsilon = \underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| $$


The above symbol convention allow us to write the risk difference between our best function in class learnt from training data and the theoretical best solution in the function class in the Universe (i.e. generalized outside the training set) as $R(\widehat{f}_n)-R(f^\*)$ .

Note $R(\widehat{f}_n)  \ge R(f^\*)$ because $R(\widehat{f}_n)$ is at least equal to $R(f^\*)$ because $R(f^\*)$ is the best model (minimal risk) on universal data. As a result we also know $R(\widehat{f}_n)-R(f^\*)$ is positive.

Add and substract $\widehat{R}_n(\widehat{f}_n)$ and $\widehat{R}_n(f^\*)$ to $R(\widehat{f}_n)-R(f^\*)$ and rearrange, we can see $R(\widehat{f}_n)-R(f^\*)$ can be grouped as 3 Terms

$$
\begin{alignat*}{4}
&&R(\widehat{f}_n)-R(f^\*)&=~~~~ [R(\widehat{f}_n)-\widehat{R}_n(\widehat{f}_n)]&& \text{call this Term 1- Generalization Gap Term}\\
&&                        &~~~~ + [\widehat{R}_n(\widehat{f}_n)-\widehat{R}_n(f^\*)] && \text{call this Term 2}\\
&&                        &~~~~ + [\widehat{R}_n(f^\*)-R(f^\*)] && \text{call this Term 3}\\
\end{alignat*}
$$

- **Term 1 - Generalization Gap** is the difference between how well the learned model, $\widehat{f}$, works in training set and in Practice (Universe).  If it is large it means $\widehat{f}_n$ work well in training data set but bad in practice, therefore, the difference is the extend of over-fitting.

- **Term 2** is the difference of risk of the learnt function on training data and the empirical risk of theoretical best model on training data. The difference is less or equal to zero (-ve) because $\widehat{f}_n$ is optimized for the training data, the theoretical best model $f^\*$ can only at best tie with $\widehat{f}_n$ on the training data set, as $f^\*$ is optimized for the universal set of data instead

- **Term 3** is the difference of risk of theoretical best model, $f^\*$, perform on the training data set and the Universe.  If the difference is large it means the picked training data set does not represent the Universe well causing the suppose best model perform bad (or too-good, for super easy data set that don't have any noise the presents in reality) on the training data set.

We have already concluded that $R(\widehat{f}_n)-R(f^\*)$ is positive  and the Term 2 is negative; And we are looking for an upper-bound of $R(\widehat{f}_n)-R(f^\*)$. We can apply Triangle Inequality $\mid a + b + c \mid~\le~\mid a \mid + \mid b \mid + \mid c \mid$, with some careful thought of the sign of $a+b+c, a, b, c$ :

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le ~~~ \mid [R(\widehat{f}_n)-\widehat{R}_n(\widehat{f}_n)] \mid && \\
&&                          &~~~~ + 0 &&  \\
&&                          &~~~~ + \mid [\widehat{R}_n(f^\*)-R(f^\*)] \mid && \\
&&                          & && \\
&&                          & && \\
&& R(\widehat{f}_n)-R(f^\*) & \le ~~~ \mid [R(\widehat{f}_n)-\widehat{R}_n(\widehat{f}_n)] \mid && \text{Term 1 remains} \\
&&                          &~~~~ + \mid [\widehat{R}_n(f^\*)-R(f^\*)] \mid && \text{Term 3 remains}\\
\end{alignat*}
$$

Both Term 1 and Term 3 are Risk difference of $R_n$ and $R$ for a particular $f$ in $F$, and we previously defined $\epsilon$ is the largest risk gap for all $f$ in $F$ of $R_n$ and $R$, therefore Term 1 and Term 3 must be less or equal to $\epsilon$, we can write the bound inequality as 

$$
\begin{alignat*}{4}
&& R(\widehat{f}_n)-R(f^\*) & \le 2~\epsilon &&  \\
&&                          & \le 2~\underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| && \because \epsilon = \underset{f \in  F}{\text{sup}}|\widehat{R}_n(f)-R(f)| \\
\end{alignat*}
$$