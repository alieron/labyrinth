---
tags:
  - co250/chapter6
  - math/optimization
complete: false
next: /labyrinth/notes/math/co250/KKT_optimality
prev: /labyrinth/notes/math/co250/convex_functions

---
### Concept
#### Subgradient
- lower bound on the function, touching at $\bar{x}$
- unique when gradient exists, but may have several 

$$
g\text{ is convex} \\
\\
\forall x, \quad h(x):= g(\bar x)+s^T(x-\bar x)\le g(x) \implies s\in \mathbb{R}^n\text{ is a subgradient} \\
\\
\\
h(x)\text{ is affine} \\
h(\bar{x}) = g(\bar{x})
$$

Gradient vector
- tangent to the function at $\bar{x}$
- using the [gradient vector](/labyrinth/notes/math/ma1521/applied_partial_differentiation#^103564)

$$
s = \nabla g(\bar{x}) \\
\\
\nabla g(x) = \begin{pmatrix}
\frac{\partial g(x)}{\partial x_{1}} \\
\vdots \\
\frac{\partial g(x)}{\partial x_{n}}
\end{pmatrix}
$$
![[temp1.png]]

#### Supporting [halfspace](/labyrinth/notes/math/co250/feasible_regions#Halfspace)
- relax NLP to LP

$$
C\text{ is convex} \\
\\
\begin{aligned}
&&& F = \{ x:s^Tx \leq \beta \}\text{ supports }C\text{ at }\bar{x} \iff \\
\\
1)&&& C\subseteq F\\
2)&&& s^Tx = \beta \iff \bar{x}\text{ is on the boundary of }F
\end{aligned}
$$

![[temp2.png]]

Halfsapce induced by subgradient
$$
C = \{ x: g(x)\leq 0 \}, g\text{ is convex} \\
\\
g(\bar{x}) = 0 \\
\\
F = \{ x: h(x):= g(\bar x)+s^T(x-\bar x) \leq 0 \}
$$

$$
\begin{align*}
&\text{Claim: }C\subseteq F \\
\\
&\text{Let }x \in C,\ g(x) \leq 0 \\
&\quad\text{then }h(x)\leq g(x) \\
\\
&\quad\therefore h(x)\leq g(x)\leq 0 \\
\\
&\therefore x \in F \implies C\subseteq F \\
&&\square
\end{align*}
$$


### Application
Verify subgradient
$$
g(x) = -x_{1}+x_{2}^{2} \\
\\
\bar{x} = (1,1)^T \\
\\
\\
s=(-1,2)^T \\
\\
\begin{aligned}
g(\bar{x}) + s^T(x-\bar{x}) &= 0-x_{1}+2x_{2}+1-2 \\
&= -x_{1}+2x_{2}-1
\end{aligned} \\
\\
\begin{aligned}
-x_{1}+2x_{2}-1  &\overset{?}{\leq} -x_{1}+x_{2}^{2} \\
2x_{2}-1  &\overset{?}{\leq} x_{2}^{2} \\
x_{2}^{2} - 2x_{2} + 1  &\overset{?}{\geq} 0 \\
x_{2}^{2} - 2x_{2} + 1 = (x_{2} - 1)^{2}  &\geq 0 \\
\end{aligned}
$$

Gradient of a function
$$
f(x) = -x_{2} + x_{1}^{2} \\
\\
\bar{x} = \begin{pmatrix}
1 \\
1
\end{pmatrix} \\
\\
\\
\nabla f(x) = \begin{pmatrix}
2x_{1} \\
-1
\end{pmatrix} \\
\\
\nabla f(\bar{x}) = \begin{pmatrix}
2 \\
-1
\end{pmatrix}
$$