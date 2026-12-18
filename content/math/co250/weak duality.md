---
tags:
  - co250/chapter4
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/shortest_path_duality
next: /labyrinth/notes/math/co250/strong_duality

---
### Summary
SEF primal to dual
$$
\max\{c^Tx:Ax= b,\ x\geq 0\} \longrightarrow \min\{b^Ty:A^Ty\geq c,\ y \in \mathbb{R}^n\}
$$

Primal to dual

| Max primal item                 | Min dual item                  |
| ------------------------------- | ------------------------------ |
| constraint $a_{i}^Tx \le b_{i}$ | variable $y_{i}\ge0$           |
| constraint $a_{i}^Tx = b_{i}$   | variable $y_{i} \text{ free}$  |
| constraint $a_{i}^Tx \ge b_{i}$ | variable $y_{i}\le0$           |
| variable $x_{i} \ge 0$          | constraint $A_{i}^T \ge c_{i}$ |
| variable $x_{i} \text{ free}$   | constraint $A_{i}^T = c_{i}$   |
| variable $x_{i} \le 0$          | constraint $A_{i}^T \le c_{i}$ |
> contraint -> reverse inequality
> variable -> keep inequality

### Concept
#### Duality
- a *dual* is a related problem that **gives bounds** on the *primal* problem

$$
\begin{gather*}
\begin{array}{rl}
\max && c^T x \\
\text{s.t. } && Ax = b \\
&& x \geq 0
\end{array}\tag{$P$} \\
\\
\begin{array}{rl}
\min && b^T y \\
\text{s.t. } && A^T y \geq c \\
&& y \in \mathbb{R}^n
\end{array}\tag{$D$}
\end{gather*}
$$

#### Weak duality
- for max primal, the dual provides an upper bound on the primal's objective
- equality only when both are optimal

$$
x\text{ feasible for (P)}\land y\text{ feasible for (D)} \implies c^Tx \leq b^Ty
$$
> all solutions to the min problem are larger than all solutions to the max problem

$$
\begin{aligned}
c^Tx &\leq (A^Ty)^Tx && \text{since }x \geq 0 \text{ and } A^Ty \geq c \\
&= y^TAx \\
&= y^Tb \\
&= b^Ty
\end{aligned}
$$

Equality implies optimality
$$
\begin{align*}
&\text{Claim: }c^T\hat{x} = \hat{y}^Tb \implies \hat{x}\text{ is primal optimal}\land \hat{y}\text{ is dual optimal} \\
\\
&\text{Suppose }c^T\hat{x} = \hat{y}^Tb \\
&\quad\begin{aligned}
& c^Tx \leq b^T\hat{y} = c^T\hat{x} \leq b^Ty \\
\\
& c^Tx \leq c^T\hat{x}, \ \hat{x}\text{ has the largest objective value out of all feasible }x \\
& b^Ty \geq b^T\hat{y}, \ \hat{y}\text{ has the smallest objective value out of all feasible }y
\end{aligned} \\
\\
&\therefore \hat{x}\text{ is primal optimal/maximum} \\
&\therefore \hat{y}\text{ is dual optimal/minimum}
\end{align*}
$$
> notice that this is essentially the [certificate for optimality](/labyrinth/notes/math/co250/LP_outcomes#Optimality)

Dual of dual is primal
$$
\begin{align*}
D: &&& \min\{b^Ty:A^Ty\geq c,\ y \in \mathbb{R}^n\} \\
\\
D\text{ to SEF}: &&& \begin{aligned}[t]
& \max\{-b^Ty:A^Ty\geq c,\ y \in \mathbb{R}^n\} && \text{flip objective} \\
& \max\{-b^Ty^+ + b^Ty^-:A^Ty^+ - A^Ty^-\geq c,\ y^+,y^- \geq 0\} && \text{constrain free variables} \\
& \max\{-b^Ty^+ + b^Ty^- + 0^Ts:A^Ty^+ - A^Ty^- - s = c,\ y^+,y^-,s \geq 0\} && \text{add slack variables}
\end{aligned} \\
\\
D_{\text{SEF}}: &&& \begin{array}{rl}
\max && \begin{pmatrix}
-b^T & b^T & 0^T
\end{pmatrix}\begin{pmatrix}
y^+ \\
y^- \\
s
\end{pmatrix} \\
\text{s.t. } && \begin{pmatrix}
A^T & -A^T & -I
\end{pmatrix}\begin{pmatrix}
y^+ \\
y^- \\
s
\end{pmatrix} = c \\
&& y^+,y^-,s\geq 0
\end{array} \\
\\
\text{Dual of }D_{\text{SEF}}: &&& \begin{array}{rl}
\min && c^Tw \\
\text{s.t. } && \begin{pmatrix}
A \\ -A \\ -I
\end{pmatrix}w \geq \begin{pmatrix}
-b \\ b \\ 0
\end{pmatrix} \\
&& w \in \mathbb{R}^n
\end{array} \\
\\
\text{Dual of }D_{\text{SEF}}\text{ to SEF}: &&& \begin{array}{rl}
\max && -c^Tw \\
\text{s.t. } && -Aw = b \\
&& -w \geq 0
\end{array} \\
\\
\text{Sub }x=-w\text{ to get }P: &&& \begin{array}{rl}
\max && c^Tx \\
\text{s.t. } && Ax = b \\
&& x \geq 0
\end{array}
\end{align*}
$$


### Application
Primal to dual
$$
\begin{align*}
P: &&& \begin{array}{rl}
\max && 3x_{1}+2x_{2} \\
\text{s.t. } && x_{1}+x_{2}\leq 4 \\
&& x_{1}+3x_{2}\leq 9 \\
&& x_{1}\leq 3 \\
&& x \geq0
\end{array} \\
\\
D: &&& \begin{array}{rl}
\max && 4y_{1}+9y_{2}+3y_{3} \\
\text{s.t. } && y_{1} \geq 0 \\
&& y_{2} \geq 0 \\
&& y_{3} \geq 0 \\
&& y_{1}+y_{2}+y_{3} \geq 2 \\
&& y_{1}+3y_{2} \geq 2
\end{array}
\end{align*}
$$