---
tags:
  - co250/chapter2
  - math/optimization
complete: false
next: /labyrinth/notes/math/co250/canonical_form
prev: /labyrinth/notes/math/co250/LP_outcomes

---
### Summary
SEF equivalents

| Feature         | SEF equivalent           |
| --------------- | ------------------------ |
| $\min f(x)$     | $\max -f(x)$             |
| $a^Tx\leq b$    | $a^Tx+s = b, \ s \geq 0$ |
| $a^Tx \geq b$   | $a^Tx-s = b, \ s \geq 0$ |
| $x\text{ free}$ | $x-u+v=0, \ u,v \geq 0$  |
| $x\leq 0$       | $x + s = 0,\ s\geq 0$    |
| $x\geq l$       | $x-s = l,\ s\geq 0$      |

### Concept
#### Standard Equality Form(SEF)
- can be solved using the [simplex algorithm](/labyrinth/notes/math/co250/simplex_algorithm)
- maximization problem
- every variable must be $x_j\geq 0$, no free variables
- constraints must be equality constraints


$$
\max\{c^Tx:Ax=b,x\ge0\}
$$

Converting to SEF
- every LP has an equivalent SEF form
- preserve infeasibility and unboundedness and permit optimal solutions to be translated both ways

1. replacing minimization, negate objective function

$$
\min f(x) \longrightarrow \max -f(x)
$$

2. replacing inequalities, add variable

$$
\begin{gather*}
a^Tx\leq b \longrightarrow a^Tx+s = b, \ s \geq 0 \\
\\
a^Tx\geq b \longrightarrow a^Tx-s = b, \ s \geq 0 \\
\end{gather*}
$$
> think of it as for $\leq$, we need to add something to the LHS for the equality to hold 

3. replacing free variables, add variables

$$
x\text{ free} \longrightarrow x = u - v, \ u, v \geq 0 
$$

### Application
[LP outcomes](/labyrinth/notes/math/co250/LP_outcomes) for complex LP
$$
\begin{gather*}
P:
\begin{array}{rl}
\max && c^T x+d^Ty \\
\text{s.t. } && Ax + By \geq c \\
&& y \geq 0
\end{array} \\
\\
P\text{ is unbounded} \iff \exists v,w, \quad c^Tv+d^Ty > 0\land Av+Bw = 0 \land w \geq 0 \\
\\
\\
\text{to SEF:} \\
\\
P': \begin{array}{rl}
\max && c^T (x^{(1)}-x^{(2)})+d^Ty \\
\text{s.t. } && A(x^{(1)}-x^{(2)}) + By \geq c \\
&& x^{(1)},x^{(2)},y \geq 0
\end{array} \\
\\
\text{unbounded certificate:} \\
\\
\exists v^{(1)},v^{(2)},w, \quad \begin{cases}
c^T (v^{(1)}-v^{(2)})+d^Tw > 0 \\
A(v^{(1)}-v^{(2)}) + Bw = 0 \\
v^{(1)},v^{(2)},w \geq 0
\end{cases} \\
\\
\begin{align*}
&(\implies) \ \text{Suppose }P\text{ is unbounded} \\
&\quad\text{then use }v=v^{(1)}-v^{(2)}, w \\
\\
\\
&(\impliedby) \ \text{TODO}
\end{align*}
\end{gather*}
$$