---
tags:
  - math235/chapter6
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/low_rank_SVD

---
### Concept
#### Pseudoinverse
- (6.4.10)
- inverse for non invertible matrices

$$
A  =U\Sigma V^* \implies A^\dagger = V\Sigma^{\dagger} U^* \\
\\
\Sigma_{n\times m} =\begin{bmatrix}
\sigma_{1} & \dots \\
\vdots & \ddots
\end{bmatrix}\implies \Sigma_{m\times n}^\dagger = \begin{bmatrix}
\dfrac{1}{\sigma_{1}} & \dots \\
\vdots & \ddots
\end{bmatrix}
$$

[Invertible](/labyrinth/notes/math/ma1522/inverse_of_square_matrices) matrices
$$
A^\dagger = A^{-1}
$$
$$
\begin{align*}
&\text{Claim: }A\text{ is invertible} \implies A^\dagger = A^{-1} \\
\\
&\quad\Sigma^{\dagger}=\operatorname{diag}\left(\frac1{\sigma_1},\ldots,\frac1{\sigma_n}\right)=\Sigma^{-1} \\
\\
&\quad\begin{aligned}
A^{\dagger}&=V\Sigma^{\dagger}U^* \\
&=V\Sigma^{-1}U^* \\
\\
A^{-1} &= (U\Sigma V^*)^{-1} \\
&= (\Sigma V^*)^{-1}U^{-1} \\
&= (V^*)^{-1}\Sigma^{-1}U^{-1} \\
&= V\Sigma ^{-1}U^* \\
&= A^{\dagger}
\end{aligned} \\
&&\square
\end{align*}
$$

#### Minimal norm solution
- (6.4.13)

$$
A\vec{x} = \vec{b} \implies \vec{x}_{0} = A^{\dagger}\vec{b} \\
\\
U\Sigma V^*\vec{x} = \vec{b} \\
\\
\vec{x}_{0} = V\Sigma^{\dagger} U^* \vec{b}
$$

TODO
### Application
Pseudoinverse
$$
A=\begin{bmatrix}1&-4\\-2&2\\2&4\end{bmatrix} \\
\\
U = \dfrac13\begin{bmatrix}-2&1&2\\1&-2&2\\2&2&1\end{bmatrix}, \quad \Sigma = \begin{bmatrix}6&0\\0&3\\0&0\end{bmatrix} \quad\text{and}\quad V = \begin{bmatrix}0&1\\1&0\end{bmatrix} \\
\\
\\
\begin{aligned} A^\dagger &= V\Sigma^{\dagger} U^* \\
&= \begin{bmatrix}0&1\\1&0\end{bmatrix} \begin{bmatrix}\dfrac16&0&0\\0&\dfrac13&0\end{bmatrix} \dfrac13\begin{bmatrix}-2&1&2\\1&-2&2\\2&2&1\end{bmatrix} \\
&= \dfrac{1}{18} \begin{bmatrix}2&-4&4\\-2&1&2\end{bmatrix}
\end{aligned}
$$

Minimal norm solution
$$
A\vec{x}=\vec{b}=\begin{bmatrix}
4 \\
1
\end{bmatrix} \\
\\
A=U\begin{bmatrix}
5 & 0 & 0 \\
0 & 1 & 0
\end{bmatrix} V^* \\
\\
\begin{aligned}
\vec{x}_{0} &= V\Sigma ^{\dagger}U^*\vec{b} \\
&= V\begin{bmatrix}
\frac{1}{5} & 0 \\
0 & 1 \\
0 & 0
\end{bmatrix}U^*\begin{bmatrix}
4 \\
1
\end{bmatrix}
\end{aligned}
$$

