---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/adjoint
next: /labyrinth/notes/math/math235/triangularization

---
### Summary
Unitary and orthogonal matrices
$$
\begin{align*}
1) && \text{Unitary:} &&& \begin{aligned}[t]
&U^* = U^{-1} \\
&U^*U = UU^* = I
\end{aligned} \\
\\
2) && \text{Orthogonal:} &&& \begin{aligned}[t]
&Q^T = Q^{-1} \\
&Q^TQ = QQ^T = I
\end{aligned}
\end{align*}
$$



### Concept
#### Unitary matrix
- conjugate is inverse

$$
U ^* = U^{-1} \\
\\
U^*U = U^{-1}U = I
$$

[Determinant](/labyrinth/notes/math/ma1522/determinants) of unitary matrices
- sits on the unit circle on the complex plane

$$
\begin{aligned}
U^* = U^{-1} &\iff U^*U = I \\
&\iff \overline{U^T}U = I
\end{aligned} \\
\\
\begin{aligned}
1 = \det(I) &= \det(\overline{U^T}U) \\
&=\det(\overline{U^T})\cdot\det(U) \\
&= \overline{\det(U^T)}\cdot \det(U) \\
&= \overline{\det(U)}\cdot \det(U) \\
&= |\det(U)|^2
\end{aligned}
$$

Unitary matrices preserve the [inner product](/labyrinth/notes/math/math235/inner_product)
$$
\begin{align*}
&\text{Claim: }U\text{ is unitary}\implies\left\langle U\vec{v},U\vec{w} \right\rangle = \left\langle \vec{v},\vec{w} \right\rangle \\
\\
&\quad\begin{aligned}[t]
\left\langle U\vec{v},U\vec{w} \right\rangle &= \overline{(U\vec{w})^T}U\vec{v} \\
&= \overline{\vec{w}^T}U^*U\vec{v} \\
&= \overline{\vec{w}^T}\vec{v}  && \text{(Unitary Matrix)}\\
&= \left\langle \vec{v},\vec{w} \right\rangle
\end{aligned}
\end{align*}
$$
> assuming the standard inner product on $\mathbb{C}^n$

Unitary matrices preserve norm
$$
\begin{align*}
&\text{Claim: }U\text{ is unitary}\implies\left\lVert U\vec{v} \right\rVert = \left\lVert \vec{v} \right\rVert \\
\\
&\quad\begin{aligned}[t]
\left\lVert U\vec{v} \right\rVert &= \sqrt{ \left\langle U\vec{v},U\vec{v} \right\rangle } \\
&= \sqrt{ \left\langle \vec{v},\vec{w} \right\rangle } && \text{(Unitary Matric preserves Inner Product)} \\
&= \left\lVert \vec{v} \right\rVert
\end{aligned}
\end{align*}
$$

#### Orthogonal matrix
- real [unitary matrix](/labyrinth/notes/math/math235/unitary_matrices#Unitary_matrix)
- transpose is inverse, no [complex conjugate](/labyrinth/notes/math/imagine/complex_numbers#Complex_conjugate)

$$
Q^T = Q^{-1} \\
\\
Q^TQ = Q^{-1}Q = I
$$
> any orthogonal matrix in the real numbers is a unitary matrix

Determininant of orthogonal matricies
$$
\begin{aligned}
Q^TQ &= I \\
\\
1=\det(I)&=\det(Q^TQ) \\
&= \det(Q^T)\det(Q) \\
&= \det(Q)\det(Q) \\
\\
\det(Q) &= \sqrt{ 1 } \\
&= \pm 1
\end{aligned}
$$


Orthonormal basis forms a orthogonal matrix


### Application
Rotation matrix are orthogonal
$$
R_\theta = \begin{bmatrix}\cos\theta & -\sin\theta \\ \sin\theta & \cos\theta\end{bmatrix} \\
\\
\begin{aligned}
R_\theta^T R_\theta &= \begin{bmatrix}\cos\theta & \sin\theta \\ -\sin\theta & \cos\theta\end{bmatrix}\begin{bmatrix}\cos\theta & -\sin\theta \\ \sin\theta & \cos\theta\end{bmatrix} \\
&= \begin{bmatrix}
\cos ^{2}\theta + \sin ^{2}\theta & -\sin\theta\cos\theta + \sin\theta\cos\theta \\
-\sin\theta\cos\theta + \sin\theta\cos\theta & \sin ^{2}\theta + \cos ^{2}\theta
\end{bmatrix} \\
&= \begin{bmatrix}
1 & 0 \\
0 & 1
\end{bmatrix} = I && \text{(Trig Identities)}
\end{aligned}
$$