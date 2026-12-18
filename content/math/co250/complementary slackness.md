---
tags:
  - co250/chapter4
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/strong_duality
next: /labyrinth/notes/math/co250/geometric_optimality

---
### Summary
Complementary slackness conditions

| Nonzero value                | Zero counterpart             |
| ---------------------------- | ---------------------------- |
| primal variable, $x_j>0$     | dual slack, $(A^Ty)_j-c_j=0$ |
| dual slack, $(A^Ty)_j-c_j>0$ | primal variable, $x_j=0$     |
| dual variable, $y_i>0$       | primal slack, $b_i-a_i^Tx=0$ |
| primal slack, $b_i-a_i^Tx>0$ | dual variable, $y_i=0$       |


### Concept
#### Complementary slackness(CS)

$$
\max\{c^Tx:Ax\le b,\ x\ge0\}\longrightarrow \min\{b^Ty:A^Ty\ge c,\ y\ge0\} \\
\\
\begin{aligned}
\text{Primal Slack:} &&& s = b-Ax \geq 0 \\
\text{Dual Slack:} &&& r = A^Ty-c \geq 0
\end{aligned} \\
\\
\\
b^Ty - c^Tx = y^Ts + x^Tr
$$

Continuation of [weak duality](/labyrinth/notes/math/co250/weak_duality)
$$
c^Tx \leq b^Ty \\
b^Ty - c^Tx \geq 0 \\
\\
\begin{aligned}
b^Ty - c^Tx &= y^Tb - y^TAx + y^TAx - c^Tx \\
&= y^T (b-Ax) + (y^TA-c^T)x \\
&= y^T \underbrace{ (b-Ax) }_{ s } + x^T\underbrace{ (A^Ty-c) }_{ r } \\
&= \sum_i y_i(b_i-a_i^Tx)+\sum_j x_j((A^Ty)_j-c_j)
\end{aligned}
$$
> each variable is paired with the slack of the corresponding dual constraint


Optimality is 0 slack
$$
x,y\text{ are optimal}\iff \forall i,\quad y_i(b_i-a_i^Tx)=0 \land \forall j,\quad x_j((A^Ty)_j-c_j)=0
$$

### Application
Optimality test
$$
c = \begin{pmatrix}
5 \\
3 \\
5
\end{pmatrix} \\
A = \begin{pmatrix}
1 & 2 & -1 \\
3 & 1 & 2 \\
-1 & 1 & 1
\end{pmatrix}, \quad b = \begin{pmatrix}
2 \\
4 \\
-1
\end{pmatrix}, \quad x\text{ free} \\
\\
\bar{x} = \begin{pmatrix}
1 \\
-1 \\
1
\end{pmatrix} \\
\\
\\
\text{1. primal feasibility:} \\
\\
A\bar{x} = \begin{pmatrix}
-2 \\
4 \\
-1
\end{pmatrix} \leq b \\
\\
\\
\text{2. complementary slackness:} \\
\\
s = b-A\bar{x} = \begin{pmatrix}
4 \\
0 \\
0
\end{pmatrix}
\\
1\text{ primal constraint is slack} \implies y_{1} = 0 \\
2,3 \text{ primal variable nonzero} \implies 2,3\text{ dual constraint is tight}
\\
\\
A^Ty \geq c \\
\\
y_{1} = 0 \\
2y_{1}+y_{2}+y_{3} = 3 \\
-y_{1} + 2y_{2} + y_{3} = 5 \\
\\
y_{2}+y_{3} = 3, 2y_{2} + y_{3} = 5 \implies y_{2} = 2, y_{3}=1 \\
\\
\bar{y} = \begin{pmatrix}
0 \\
2 \\
1
\end{pmatrix} \\
\\
\\
\text{3. dual feasibilty:} \\
\\
A^T\bar{y} = \begin{pmatrix}
5 \\
3 \\
5
\end{pmatrix} \geq c \\
\\
\\
\text{verifying optimality:} \\
\\
c^T\bar{x} = 7 = b^T\bar{y}
$$