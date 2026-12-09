---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/unitary_matrices
next: /labyrinth/notes/math/math235/orthogonal_diagonalization_II

---
### Concept
#### Schur's Triagnularization Theorem
- every $n\times n$ matrix can be represented as an upper triangular matrix

$$
U^* A U = T = \begin{bmatrix}\lambda_1 & * & * \\ 0 & \ddots & * \\ 0 & 0 & \lambda_n\end{bmatrix}
$$

Proof by induction
$$
\begin{align*}
V_1^*AV_1 &= \begin{bmatrix}\, & {\vec{v}_1}^\ast & \\ & {\vec{w}_2}^\ast & \\ & \vdots & \\ & {\vec{w}_n}^\ast & \,\end{bmatrix} A \begin{bmatrix}\vec{v}_1 & \vec{w}_2 & \cdots & \vec{w}_n \end{bmatrix} \\
&= \begin{bmatrix}\, & {\vec{v}_1}^\ast & \\ & {\vec{w}_2}^\ast & \\ & \vdots & \\ & {\vec{w}_n}^\ast & \,\end{bmatrix} \begin{bmatrix}A\vec{v}_1 & A\vec{w}_2 & \cdots & A\vec{w}_n \end{bmatrix} \\
&= \begin{bmatrix}\, & {\vec{v}_1}^\ast & \\ & {\vec{w}_2}^\ast & \\ & \vdots & \\ & {\vec{w}_n}^\ast & \,\end{bmatrix} \begin{bmatrix}\lambda\vec{v}_1 & A\vec{w}_2 & \cdots & A\vec{w}_n \end{bmatrix} \\
&= \begin{bmatrix}\left\langle \lambda \vec{v}_1, \vec{v}_1\right\rangle & \left\langle A \vec{w}_2, \vec{v}_1\right\rangle & \cdots & \left\langle A\vec{w}_n, \vec{v}_1\right\rangle \\ \left\langle \lambda \vec{v}_1, \vec{w}_2\right\rangle & \left\langle A\vec{w}_2, \vec{w}_2\right\rangle & \cdots & \left\langle A\vec{w}_n, \vec{w}_2\right\rangle \\ \vdots & \vdots & \ddots & \vdots \\ \left\langle \lambda \vec{v}_1, \vec{w}_n\right\rangle & \left\langle A\vec{w}_2, \vec{w}_n\right\rangle & \cdots & \left\langle A\vec{w}_n, \vec{w}_n\right\rangle \end{bmatrix} \\
&= \left[ \begin{array}{c|ccc} \lambda & * & * & * \\ \hline 0 & & & \\ \vdots & & B & \\ 0 & & & \end{array} \right]
\end{align*}
$$

#### Cayley-Hamilton Theorem
$$
\begin{align*}
&\text{Claim: }C_A(A)=0_{n\times n} \\
\\
&\quad\begin{aligned}
& A = UTU^* \implies C_{A}(\lambda) = C_{T}(\lambda) = (\lambda_{1} - \lambda)\dots(\lambda_{n}-\lambda) \\
\\
&\begin{aligned}
C_A(A) &= (\lambda_1I-A)\cdots(\lambda_nI-A) \\
&= (\lambda_1I - UTU^*)\cdots(\lambda_nI - UTU^*) \\
&= (\lambda_1UU^* - UTU^*)\cdots(\lambda_nUU^* - UTU^*) \\
&= U(\lambda_1I - T)U^*\cdots U(\lambda_nI - T)U^* \\
&= UC_A(T)U^*
\end{aligned}
\end{aligned}
\end{align*}
$$



### Application
Matrix powers using Cayley-Hamilton
- $A^3$

$$
C_{A}(\lambda) = \lambda^{2} -2\lambda -1 \\
\\
C_{A}(A) = A^{2} - 2A - I = 0 \\
\\
\begin{aligned}
A^{2} &= 2A+I \\
A^{3} &= 2A^{2} + A \\
&= 2(2A+I) +A \\
&= 5A + 2A
\end{aligned}
$$

- $A^{-1}$

$$
C_{A}(\lambda) = \lambda^{2} +4\lambda +1 \\
\\
C_{A}(A) = A^{2} +4A +I = 0 \\
\\
\begin{aligned}
I &= -A^{2} - 4A \\
&= A\underbrace{ (-A-4I) }_{ A^{-1} } \\
A^{-1} &= -A-4I
\end{aligned}
$$

- $A^{-2}$

$$
C_{A}(\lambda) = \lambda^{2} +2\lambda -1 \\
\\
C_{A}(A) = A^{2} +2A +I = 0 \\
\\
\begin{aligned}
I &= \frac{1}{3}A^{2} + \frac{2}{3}A \\
&= A\underbrace{ \left( \frac{1}{3}A + \frac{2}{3}I \right) }_{ A^{-1} } \\
A^{-1} &= \frac{1}{3}A + \frac{2}{3}I \\
A^{-2} &= \left( \frac{1}{3}A + \frac{2}{3}I \right)A ^{-1} \\
&= \frac{1}{3}I + \frac{2}{3}A^{-1} \\
&= \frac{1}{3}I + \frac{2}{3}\left( \frac{1}{3}A + \frac{2}{3}I \right) \\
&= \frac{2}{9}A + \frac{7}{0}I
\end{aligned}
$$