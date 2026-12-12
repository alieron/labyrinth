---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/triangularization
pred: "[orthogonal diagonalization](/labyrinth/notes/math/ma1522/orthogonal_diagonalization)"
next: /labyrinth/notes/math/math235/spectral_theorem

---
### Summary
Orthogonal diagonalizability
$$
\begin{align*}
1) && \text{Unitarily Diagonalizable:} &&& \begin{aligned}[t]
&U^* = U^{-1} \\
&U^*AU = D  \iff AA^* = A^*A && \text{(Normal)}\\
&A = UDU^*
\end{aligned} \\
\\
2) && \text{Orthogonally Diagonalizable:} &&& \begin{aligned}[t]
&Q^T = Q^{-1} \\
&Q^TAQ = D \iff A =A^T && \text{(Symmetric)}\\
&A = QDQ^T
\end{aligned}
\end{align*}
$$

Properties of normal matrices
TODO
$$
\begin{align*}
1) && \text{:} &&& \left\lVert A\vec{x} \right\rVert = \left\lVert A^*\vec{x} \right\rVert \\
\\
2) &&  &&&  \\
\\
3) && &&& 
\end{align*}
$$
### Concept
#### Unitary diagonalization
- if there is a basis of orthonormal eigenvectors

$$
U^*AU = D
$$

Normal matrix
$$
A\text{ is unitarily diagonalizable} \iff AA^* = A^*A\\
\\
A = UDU^* \\
\begin{aligned}
A^* &= (UDU^*)^* \\
&= (DU^*)^*U^* \\
&= (U^*)^*D^* U^* \\
&= UD^* U^*
\end{aligned} \\
\\
\begin{aligned}
AA^* &= (UDU^*)(UD^*U^*) \\
&= UDD^*U^* \\
&= UD^*DU^* \\
&= A^*A
\end{aligned}
$$

Norm preserved
- (5.4.10(a))

$$
\begin{align*}
&\text{Claim: }\vec{x}\in\mathbb{F}^n, \ \left\lVert A\vec{x} \right\rVert = \left\lVert A^*\vec{x} \right\rVert \\
\\
&\quad\begin{aligned}
\|A\vec{x}\|^2 &= (A\vec{x})^* (A\vec{x}) \\
&= \vec{x}^* A^* A \vec{x} \\
&= \vec{x}^* A A^* \vec{x} \\
&= (A^* \vec{x})^* (A^*\vec{x}) \\
&= \|A^*\vec{x}\|^2
\end{aligned} \\
&&\square
\end{align*}
$$

Flip eigenvalue
- (5.4.10(b))

$$
\begin{align*}
&\text{Claim: }\vec{x}\in\mathbb{F}^n\text{ is an eigenvector with value }\lambda\text{ for }A \implies \vec{x}\text{ is an eigenvector with value }\overline\lambda\text{ for }A^* \\
\\
&\text{Suppose }A\vec{x}=\lambda\vec{x} \\
\\
&\quad\text{to show }A^*\vec{x}=\overline{\lambda}\vec{x}\text{ we can show }\left\lVert A^*\vec{x} - \overline{\lambda}\vec{x} \right\rVert=0 \\
\\
&\quad\begin{aligned}
\left\lVert A^*\vec{x} - \overline{\lambda}\vec{x} \right\rVert &= \left\lVert (A^*-\overline{\lambda} I)\vec{x} \right\rVert \\
&= \left\lVert (A^*-\overline{\lambda} I)^*\vec{x} \right\rVert && \text{(Norm preserved)}\\
&= \left\lVert (A-\lambda I)\vec{x} \right\rVert \\
&= \left\lVert \vec{0} \right\rVert = 0
\end{aligned} \\
&&\square
\end{align*}
$$

Distinct eigenvectors are orthogonal
- (5.4.10(c))

$$
\begin{align*}
&\text{Claim: }\vec{x},\vec{y} \in \mathbb{F}^n\text{ are eigenvectors of }A\text{ with eigenvalues } \lambda\neq \mu \implies \left\langle \vec{x},\vec{y} \right\rangle = 0 \\
\\
&\quad\begin{aligned}
\lambda\left\langle \vec{x}, \vec{y}\right\rangle &= \left\langle \lambda \vec{x}, \vec{y}\right\rangle \\
&= \left\langle A\vec{x}, \vec{y}\right\rangle \\
&= \left\langle \vec{x}, A^*\vec{y}\right\rangle && \text{(Fundemental property of ajoint)}\\
&= \left\langle \vec{x}, \overline{\mu}\vec{y}\right\rangle && \text{(Flip eigenvalue)}\\
&= \mu\left\langle \vec{x}, \vec{y}\right\rangle
\end{aligned} \\
\\
&\quad (\lambda - \mu)\left\langle \vec{x}, \vec{y}\right\rangle=0 \implies \left\langle \vec{x}, \vec{y}\right\rangle=0 \\
&&\square
\end{align*}
$$

Self-adjoint
- aka hermitian

$$
A = A^* \\
\\
A = A^* \implies AA^* = AA = A^*A
$$
> the diagonal entries of a self-adjoint matrix must be real, if not $A\neq A^*$

#### Orthogonal diagonalization
$$
Q^TAQ = D
$$
> the same as [unitary diagonalization](/labyrinth/notes/math/math235/orthogonal_diagonalization_II#Unitary_diagonalization) but for real matrices

Symmetric
- same as self-adjoint, over $\mathbb{R}$

$$
A = A^T
$$

### Application
Self-adjoint matrix
$$
A=\begin{bmatrix}1&2-i\\2+i&3\end{bmatrix} \\
\\
\begin{aligned}
A^* &= \overline{A^T} \\
&= \begin{bmatrix}\overline{1}&\overline{2+i}\\ \overline{2-i}&\overline{3}\end{bmatrix} \\
&= \begin{bmatrix}1&2-i\\2+i&3\end{bmatrix} = A
\end{aligned}
$$

Normal matrix
$$
A = \begin{bmatrix}
1-i & -1-i \\
1-i & 1 
\end{bmatrix} \\
\\
A^* = \begin{bmatrix}
1+i & 1+i \\
-1+i & 1 
\end{bmatrix} \neq A \\
\\
\therefore A\text{ is not self-adjoint} \\
\\
\\
\begin{aligned}
AA^* &= \begin{bmatrix}
1-i & -1-i \\
1-i & 1 
\end{bmatrix}\begin{bmatrix}
1+i & 1+i \\
-1+i & 1 
\end{bmatrix} \\
&= \begin{bmatrix}
(1-i)(1+i) + (-1-i)(-1+i) & (1-i)(1+i) + (-1-i)(1) \\
(1-i)(1+i) + (1)(-1+i) & (1-i)(1+i) + (1)(1)
\end{bmatrix} \\
&= \begin{bmatrix}
(1-i+i-i^{2}) + (1+i-i-i^{2})  & (1-i+i-i^{2}) + (-1-i) \\
(1-i+i-i^{2})  + (-1+i) & (1-i+i-i^{2}) + 1
\end{bmatrix} \\
&= \begin{bmatrix}
2 + 2  & 2 + (-1-i) \\
2  + (-1+i) & 2 + 1
\end{bmatrix} \\
&= \begin{bmatrix}
4  & 1-i \\
1+i & 3
\end{bmatrix} \\
\\
A^*A &= \begin{bmatrix}
4  & 1-i \\
1+i & 3
\end{bmatrix} = AA^*
\end{aligned} \\
\\
\therefore A\text{ is normal}
$$

