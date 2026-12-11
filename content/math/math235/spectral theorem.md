---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/orthogonal_diagonalization_II
next: /labyrinth/notes/math/math235/gram_matrix

---
### Summary
Spectral theorem
$$
\begin{align*}
1) && \text{Self-Adjoint:} &&& A\text{ is self-adjoint} \iff A\text{ is unitarily diagonalizable}\land A\text{'s eigenvalues are real} \\
\\
2) && \text{Symmetric:} &&& A\text{ is symmetric} \iff A\text{ is orthogonaly diagonalizable} \\
\\
3) && \text{Normal:} &&& A\text{ is normal} \iff A\text{ is unitarily diagonalizable}
\end{align*}
$$

### Concept
#### Spectral theorem
Self-adjoint matrices
- (5.4.5)

$$
\begin{align*}
&\text{Claim: }A\text{ is self-adjoint} \iff A\text{ is unitarily diagonalizable}\land A\text{'s eigenvalues are real} \\
\\
&(\implies) \ \text{Suppose }A\text{ is self-adjoint} \\
&\quad\begin{aligned}
& \text{then }U^*AU = T \qquad \text{(Schur's Theorem)} \\
\\
&\quad \begin{aligned}
T^* &= (U^*AU)^* \\
&= U^*A^*U \\
&= U^*AU && \text{(Self-adjoint, }A = A^*\text{)} \\
& = T
\end{aligned}\\
\\
&\quad T\text{ is upper triangular} \land T = T^* \implies T\text{ is diagonal} \\
\\
&\therefore A\text{ is unitarily diagonalizable} \\
\\
&\quad \begin{aligned}
A\text{ is self-adjoint} &\implies A\text{'s diagonal entries are real} \\
&\implies A\text{'s eigenvalues are real}
\end{aligned} \\
\\
&\therefore A\text{'s eigenvalues are real}
\end{aligned} \\
\\
\\
&(\impliedby) \ \text{Suppose }A\text{ is unitarily diagonalizable}\land A\text{'s eigenvalues are real} \\
&\quad\begin{aligned}
&\text{then }D \in M_{n\times n}(\mathbb{R}) \implies D^* = D^T = D \\
\\
&\quad\begin{aligned}
A^* &= (UDU^*)^* \\
&= UD^*U^* \\
&= UDU^* \\
&= A
\end{aligned} \\
\\
&\therefore A\text{ is self-adjoint}
\end{aligned} \\
\\
&\therefore A\text{ is self-adjoint} \iff A\text{ is unitarily diagonalizable}\land A\text{'s eigenvalues are real} \\
&&\square
\end{align*}
$$

Symmetric matrices
- (5.4.7)

$$
\begin{align*}
&\text{Claim: }A\text{ is symmetric} \iff A\text{ is orthogonaly diagonalizable} \\
\\
&(\implies) \ \text{Suppose }A\text{ is symmetric} \\
&\quad\begin{aligned}
& \text{then }A\text{ is self-adjoint} \implies \exists U\in M_{n\times n}(\mathbb{C}), D\in M_{n\times n}(\mathbb{R}) ,\quad A=UDU^* \\
\\
&\quad U\text{ provided by Schur's Theorem is orthogonal when }A\text{ is real}\\
\\
&\quad A=UDU^*=UDU^T \\
\\
&\therefore A\text{ is orthogonaly diagonalizable}
\end{aligned} \\
\\
\\
&(\impliedby) \ \text{Suppose }A\text{ is orthogonaly diagonalizable} \\
&\quad\begin{aligned}
&\text{then }A = QDQ^T \\
\\
&\quad\begin{aligned}
A^T &= (QDQ^T)^T \\
&= QD^TQ^T \\
&= QDQ^* \\
&= A
\end{aligned} \\
\\
&\therefore A\text{ is symmetric}
\end{aligned} \\
\\
&\therefore A\text{ is symmetric} \iff A\text{ is orthogonaly diagonalizable} \\
&&\square
\end{align*}
$$

Normal matrices
- (5.4.8) 

$$
\begin{align*}
&\text{Claim: }A\text{ is normal} \iff A\text{ is unitarily diagonalizable} \\
\\
&(\implies) \ \text{Suppose }A\text{ is normal} \\
&\quad\begin{aligned}
&\text{then }U^*AU = T \qquad \text{(Schur's Theorem)} \\
\\
&\quad \begin{aligned}
TT^* &= (U^*AU)(U^*AU)^* \\
&= (U^*AU)(U^*A^*U) \\
&= U^*AA^*U \\
&= U^*A^*AU && \text{(Normal, }AA^* = A^*A\text{)} \\
&= (U^*A^*U)(U^*AU) \\
& = T^*T
\end{aligned}\\
\\
&\quad T\text{ is upper triangular} \land TT^* = T^*T \implies T\text{ is diagonal} \\
\\
&\therefore A\text{ is unitarily diagonalizable}
\end{aligned} \\
\\
\\
&(\impliedby) \ \text{Suppose }A\text{ is unitarily diagonalizable} \\
&\quad\begin{aligned}
&\text{then }A = UDU^* \\
\\
&\quad\begin{aligned}
AA^* &= (UDU^*)(UDU^*)^* \\
&= (UDU^*)(UD^*U^*) \\
&= UDD^*U^* \\
&= UD^*DU^* \\
&= (UD^*U^*)(UDU^*) \\
&= A^*A
\end{aligned} \\
\\
&\therefore A\text{ is normal}
\end{aligned} \\
\\
&\therefore A\text{ is symmetric} \iff A\text{ is orthogonaly diagonalizable} \\
&&\square
\end{align*}
$$

#### Spectral theorem for operators
$$
L: V\to V \\
A = [L]_{\mathcal{B}} \\
\\
V = \mathbb{C}^n, \ \text{there is an orthonormal basis for }V\text{ containing the eignevectors of }L \iff A\text{ is normal} \\
\\
V = \mathbb{R}^n, \ \text{there is an orthonormal basis for }V\text{ containing the eignevectors of }L \iff A\text{ is symmetric} \\
$$

### Application
Unitary diagonalization
$$
A=\begin{bmatrix}1&1-i\\1+i&0\end{bmatrix} \\
\\
A^*=A \implies A\text{ is self-adjoint} \implies A\text{ is unitarily diagonalizable} \\
\\
1. \text{ find an eigenbasis} \\
\\
C_A(\lambda)=(\lambda+1)(\lambda-2) \\
\lambda_1=-1 ,\ \lambda_2=2 \\
\\
A - \lambda_1 I = \begin{bmatrix}2&1-i\\1+i&1\end{bmatrix} \to \begin{bmatrix}1&\dfrac12(1-i)\\0&0\end{bmatrix} \\
\\
E_{1} = \operatorname{span}\left\{\begin{bmatrix}-\dfrac12+\dfrac12 i\\1\end{bmatrix}\right\} =\operatorname{span}\left\{\begin{bmatrix}-1+i\\2\end{bmatrix}\right\}\\
\\
A - \lambda_2 i = \begin{bmatrix}-1&1-i\\1+i&-2\end{bmatrix} \to \begin{bmatrix}1&-1+i\\0&0\end{bmatrix} \\
\\
E_{2} = \operatorname{span}\left\{\begin{bmatrix}1-i\\1\end{bmatrix}\right\} \\
\\
\\
2. \text{ check orthogonality} \\
\\
\left\langle \begin{bmatrix}-1+i\\2\end{bmatrix}, \begin{bmatrix}1-i\\1\end{bmatrix}\right\rangle = (-1+i)\overline{(1-i)}+2\overline{(1)} = -2+2 = 0 \\
\\
\\
3. \text{ orthonormal basis} \\
\\
\left\{\dfrac{1}{\sqrt6}\begin{bmatrix}-1+i\\2\end{bmatrix},\dfrac{1}{\sqrt3}\begin{bmatrix}1-i\\1\end{bmatrix}\right\} \\
\\
U = \begin{bmatrix}\dfrac{1}{\sqrt 6}(-1 + i) & \dfrac{1}{\sqrt 3}(1 - i)\\\dfrac{2}{\sqrt 6} & \dfrac{1}{\sqrt 3}\end{bmatrix} \\
\\
U^*AU = \operatorname{diag}(-1, 2)
$$

Normal upper triangular matrix is diagonal
$$
A = \begin{bmatrix}
a & b & c \\
0 & d & e \\
0 & 0 & f
\end{bmatrix} \\
\\
\\
AA^T = \begin{bmatrix}
a^{2}+b^{2}+c^{2} & bd + ce & cf \\
bd+ce & d^{2}+e^{2} & ef \\
cf & ef & f^{2}
\end{bmatrix} \\
\\
A^TA = \begin{bmatrix}
a^{2} & ab & ac \\
ab & b^{2}+d^{2} & bc+de \\
ac & bc+de & c^{2}+e^{2}+f^{2}
\end{bmatrix} \\
\\
AA^T = A^TA \implies b=0, c=0, e=0 \\
\\
\therefore A = \begin{bmatrix}
a & 0 & 0 \\
0 & d & 0 \\
0 & 0 & f
\end{bmatrix}
$$