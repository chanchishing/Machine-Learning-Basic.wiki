## Derivation of Bias-Variance Tradeoff 

### 1 Setup

Assume there is a true underlying relationship between an input $x$ and a target $y$ defined as:

$$ y = f(x) + \epsilon $$

Where: 
- $f(x)$ is the true deterministic function.
- $\epsilon$ is the irreducible error (noise) with mean zero and variance $\sigma^2$

  - $E[\epsilon]=0$
  - $Var(\epsilon)=E[\epsilon^2] - (E[\epsilon])^2$<br>
    &nbsp;- $=E[\epsilon^2] - (E[\epsilon])^2$




 .
E
[
ϵ
]
=
0
E[ϵ]=0
V
a
r
(
ϵ
)
=
E
[
ϵ
2
]
−
(
E
[
ϵ
]
)
2
=
σ
2
Var(ϵ)=E[ϵ 
2
 ]−(E[ϵ]) 
2
 =σ 
2
 
We train a model 
f
^
(
x
)
f
^
​
 (x) on a dataset 
D
D. Because the dataset 
D
D is drawn randomly from a population, our prediction 
f
^
(
x
)
f
^
​
 (x) is a random variable.