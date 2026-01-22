## Derivation of Bias-Variance Tradeoff 

### 1 Setup

Assume there is a true underlying relationship between an input $x$ and a target $y$ defined as:

$$ y = f(x) + \epsilon $$

Where: 
- $f(x)$ is the true deterministic function
- $\epsilon$ is the irreducible error (noise) with mean zero and variance $\sigma^2$ and independent to $y$

  - $E[\epsilon]=0$
  - $Var(\epsilon)=E[\epsilon^2] - (E[\epsilon])^2=\sigma^2$<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
$=E[\epsilon^2]=\sigma^2$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $\because E[\epsilon]=0$
    
We train a model $\widehat{f}(x)$ on a dataset $D$. Because the dataset $D$ is drawn randomly from a population, our prediction $\widehat{f}(x)$ is a random variable.

### 2 Objective

Calculate the **Expected Mean Squared Error (MSE) of our model for a new data point $x$. (Since $x$ is a single data point Expected Mean Squared Error is same as Expected Squared Error).

$$ MSE(x) = E\left[ (y - \widehat{f}(x))^2 \right] $$

### 3 Derivation

$$
\begin{alignat*}{4}
&&MSE(x) &=E\left[ (y - \widehat{f}(x))^2 \right] && \\
&&       &=E\left[ (f(x) + \epsilon - \widehat{f}(x))^2 \right] && \text{substitute $y = f(x) + \epsilon$} \\
&&       &=E\left[ (f(x) - \widehat{f}(x) + \epsilon)^2  \right] &&  \\
&&       &=E\left[ (f(x) - \widehat{f}(x))^2 + \epsilon^2 + 2(f(x) - \widehat{f}(x))\epsilon \right] && \because (a+b)^2=a^2+b^2+2ab\\
&&       &=E\left[ (f(x) - \widehat{f}(x))^2 \right] + E[\epsilon^2] + E\left[ 2(f(x) - \widehat{f}(x))\epsilon \right]&& \because E[A+B]=E[A]+E[B]\\
&&       &=E\left[ (f(x) - \widehat{f}(x))^2 \right] + E[\epsilon^2] + 2E\left[ (f(x) - \widehat{f}(x) \right] E\left[\epsilon \right]&& \because \epsilon 
\text{ independent of } y \\
&&       &=E\left[ (f(x) - \widehat{f}(x))^2 \right] + E[\epsilon^2] && \because E[\epsilon]=0 \text{ see setup} \\
&&       &=E\left[ (f(x) - \widehat{f}(x))^2 \right] + \sigma^2 && \because E[\epsilon^2]=\sigma^2 \text{ see setup} \\
&&       &=E\left[ (f(x) - E[\widehat{f}(x)]) +(E[\widehat{f}(x)] - \widehat{f}(x)))^2 \right] + \sigma^2 && \text{minus $E[\widehat{f}(x)]$ and add it back to the 1st term} \\
&&       &~  && \text{expand using } (a+b)^2=a^2+b^2+2ab \\
&&       &=E\left[ (f(x) - E[\widehat{f}(x)])^2 \right] && \text{call this Term 1} \\
&&       &~~~~+E\left[ ((E[\widehat{f}(x)] - \widehat{f}(x))^2 \right] &&  \text{call this Term 2}\\
&&       &~~~~+E\left[ 2 (f(x) - E[\widehat{f}(x)]) (E[\widehat{f}(x)] - \widehat{f}(x)) \right] &&  \text{call this Term 3}\\
&&       &~~~~+ \sigma^2 &&  \\
\end{alignat*}
$$

<br>

Term 3 is actually $0$:

$$
\begin{alignat*}{4}
&& \text{Term 3} &=E\left[ 2 (f(x) - E[\widehat{f}(x)]) (E[\widehat{f}(x)] - \widehat{f}(x)) \right] &&  \text{$f(x)$ is a constant as $x$ is a single data point}\\
&&               &                                                                                   &&  \text{$E[\widehat{f}(x)]$ is also a constant as} \\
&&               &                                                                                   &&  \text{expectation of a random variable is a constant}\\
&&               &= 2 (f(x) - E[\widehat{f}(x)]) \cdot E\left[ E[\widehat{f}(x)] - \widehat{f}(x) \right] && \text{factor out constants from expectation on scaler}\\
&&               &                                                                                        && \text{multiple of random variable}\\
&&               &= 2 (f(x) - E[\widehat{f}(x)]) \cdot \left(E\left[ E[\widehat{f}(x)]\right] - E\left[\widehat{f}(x) \right]\right) && \\
&&               &= 2 (f(x) - E[\widehat{f}(x)]) \cdot \left(E\left[\widehat{f}(x)\right] - E\left[\widehat{f}(x) \right]\right) && \text{expectation on an expectation}\\
&&               &                                                                                                              && \text{is just the inner expectation}\\
&&               &= 2 (f(x) - E[\widehat{f}(x)]) \cdot 0 && \\
&&               &= 0 && \\
\end{alignat*}
$$

Term 1 is actually the $Bias^2$:

$$
\begin{alignat*}{4}
&&\text{Term 1}&=E\left[ (f(x) - E[\widehat{f}(x)])^2 \right] && \text{$f(x)$ and $E[\widehat{f}(x)])$ are constant} \\
&&             &= (f(x) - E[\widehat{f}(x)])^2  && \text{Bias is defined as difference between true value and expected value of estimator} \\
&&             &= \text{Bias}^2  &&  \\
\end{alignat*}
$$

Term 2 is actually the Variance:

$$
\begin{alignat*}{4}
&& \text{Term 2}&=E\left[ ((E[\widehat{f}(x)] - \widehat{f}(x))^2 \right] && \\
&&              &=Var(\widehat{f}(x)) && \text{as discussed in 1 Setup, $\widehat{f}(x)$ is a random variable} \\
&&              &                     && \text{definition variance of random variable $X$ is $E[(E[X]-X)^2]$} \\
\end{alignat*}
$$

Putting in all together

$$
\begin{alignat*}{4}
&&MSE(x) &=E\left[ (y - \widehat{f}(x))^2 \right] && \\
&&       &=E\left[ (f(x) - E[\widehat{f}(x)])^2 \right] && \text{Term 1 is $\text{Bias}^2$} \\
&&       &~~~~+E\left[ ((E[\widehat{f}(x)] - \widehat{f}(x))^2 \right] &&  \text{Term 2 is Variance}\\
&&       &~~~~+E\left[ 2 (f(x) - E[\widehat{f}(x)]) (E[\widehat{f}(x)] - \widehat{f}(x)) \right] &&  \text{Term 3 is zero}\\
&&       &~~~~+ \sigma^2 && \text{Irreducible Error} \\
&&       & &&  \\
&&MSE(x) &=\text{Bias}^2+\text{Variance} + \text{Irreducible Error} && \\
\end{alignat*}
$$

### 4 The trade-off
MSE is make up of three components, $\text{Bias}^2$, Variance and Irreducible Error. Irreducible Error is error that we cannot change so when we try to minimize MSE by adjusting model complexity we cannot just blindly to reduce Bias(or Variance), we need to observe the effect of reducing Bias(or Variance) on Variance(or Bias).