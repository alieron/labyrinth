---
tags:
  - math235/chapter6
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/gram_matrix
next: /labyrinth/notes/math/math235/SVD_II

---
### Concept
#### Singular values/vectors
$$
A^*A\text{ is a gram matrix} \\
\\
\begin{aligned}
\text{Eigenvalues of }A^*A:&&&\lambda_{1}, \dots, \lambda_{n} \\
\text{Eigenvectors of }A^*A:&&&\vec{v}_{1}, \dots, \vec{v}_{n} \\
\\
\text{Singular values of }A:&&& \sigma_{1} = \sqrt{ \lambda_{1} } , \dots , \sigma_{n} = \sqrt{ \lambda_{n} } \\
\text{Singular vectors of }A:&&&\vec{v}_{1}, \dots, \vec{v}_{n}
\end{aligned}
$$

Adjoint product is self-adjoint
- (6.1.1)

$$
\begin{align*}
&\text{Claim: }A^*A \text{ is self-adjoint}\land \text{its eigenvalues are nonnegative real numbers} \\
\\
&1) \ A^*A \text{ is self-adjoint} \\
\\
&\quad \begin{aligned}
(A^*A)^* &= A^* (A^*)^* \\
&= A^*A
\end{aligned} \\
\\
&2) \ \text{Let }\lambda\text{ be the eigenvalue of eigenvector }\vec{x}\text{ of }A^*A \\
&\quad \text{then }A^*A\vec{x} = \lambda \vec{x} \\
\\
&\quad\lambda \left\lVert \vec{x} \right\rVert^2 = \lambda\left\langle \vec{x}, \vec{x}\right\rangle = \left\langle \lambda\vec{x}, \vec{x}\right\rangle = \left\langle A^* A\vec{x}, \vec{x}\right\rangle = \left\langle A\vec{x}, A\vec{x}\right\rangle = \left\lVert A\vec{x} \right\rVert^2 \\
\\
&\quad \vec{x}\text{ is an eigenvector}\implies \left\lVert \vec{x} \right\rVert \neq 0 \\
\\
&\therefore \lambda = \frac{\left\lVert A\vec{x} \right\rVert^{2}}{\left\lVert \vec{x} \right\rVert} \geq 0 \\
&&\square
\end{align*}
$$

Positive definiteness
$$
\begin{align*}
&A^*A = \begin{bmatrix}
a_{11} & \dots & * \\
\vdots & \ddots & \vdots \\
* & \dots & a_{nn}
\end{bmatrix} \\
\\
&\text{Claim: }\forall i, \ a_{ii}\geq 0 \\
\\
&\quad\begin{aligned}
e_{i}^*A^*Ae_{i} &= e_{i}^*A^*Ae_{i} \\
&= (Ae_{i})^*(Ae_{i}) \\
&= \left\langle Ae_{i},Ae_{i} \right\rangle \geq 0 && \text{(Positive definiteness)}
\end{aligned}
\end{align*}
$$
> these are the same properties as the [gram matrix](/labyrinth/notes/math/math235/gram_matrix), self-adjoint <=> conjugate symmetry, positive diagonal entries <=> positive definiteness

Distinct singular vectors are orthogonal
- (6.1.7)

$$
\begin{align*}
&\vec{x},\vec{y}\text{ are singular vectors of }A\text{ with singular values }\sigma_{1},\sigma_{2} \\
\\
&\text{Claim: }\sigma_{1}\neq\sigma_{2} \implies \left\langle \vec{x},\vec{y} \right\rangle = 0 \\
\\
&\text{Let }B = A^*A, \ \lambda_{i} = \sigma_{i}^{2} \\
&\quad\text{then }B\text{is self-adjoint} \implies B\text{ is normal} \\
\\
&\quad\begin{aligned}
\text{and }\sigma_{1}\neq\sigma_{2} &\implies \lambda_{1}\neq \lambda_{2}\\
&\implies \left\langle \vec{x},\vec{y} \right\rangle = 0 && \text{(Distinct eigenvectors of)}
\end{aligned} \\
\\
&\therefore \left\langle \vec{x},\vec{y} \right\rangle = 0 \\
&&\square
\end{align*}
$$

Nullspace
- (6.1.8)

$$
\begin{align*}
&\text{Claim: }\operatorname{Null}(A^*A)=\operatorname{Null}(A) \\
\\
&(\subseteq)\ \text{Suppose }\vec{x} \in \operatorname{Null}(A) \implies A\vec{x} = \vec{0} \\
\\
&\quad A^*A\vec{x} = A^*\vec{0} = \vec{0} \\
\\
&\quad\therefore \vec{x} \in \operatorname{Null}(A) \implies \operatorname{Null}(A^*A)\subseteq\operatorname{Null}(A) \\
\\
\\
&(\supseteq) \ \text{Suppose }\vec{x}\in\operatorname{Null}(A^*A) \\
\\
&\quad\begin{aligned}
\left\langle A\vec{x},A\vec{x} \right\rangle &= \left\langle \vec{x},A^*A\vec{x} \right\rangle && \text{(Fundemental property of adjoint)} \\
&= \left\langle \vec{x},\vec{0} \right\rangle = 0
\end{aligned} \\
\\
&\quad\therefore A\vec{x} = \vec{0} \implies \vec{x}\in \operatorname{Null}(A) \implies \operatorname{Null}(A)\subseteq\operatorname{Null}(A^*A) \\
\\
\\
&\therefore \operatorname{Null}(A^*A)=\operatorname{Null}(A) \\
&&\square
\end{align*}
$$

Multiplicity of singular values
- (6.1.9)

TODO


### Application
Singluar values/vectors
$$
A=\begin{bmatrix}0&2\\-3&0\end{bmatrix} \\
\\
A^*A = A^T A = \begin{bmatrix}0&-3\\2&0\end{bmatrix} \begin{bmatrix}0&2\\-3&0\end{bmatrix} = \begin{bmatrix}9&0\\0&4\end{bmatrix} \\
\\
\lambda_1=9, \ \lambda_2=4 \\
\sigma_1=3, \ \sigma_2=2 \\
\\
\vec{v}_1=\begin{bmatrix}1\\0\end{bmatrix}, \ \vec{v}_2=\begin{bmatrix}0\\1\end{bmatrix}
$$

Compute singular values
$$
A = \begin{bmatrix}
1 \\
2 \\
3
\end{bmatrix} \\
\\
A^*A = A^TA = \begin{bmatrix}
1+4+9
\end{bmatrix} = \begin{bmatrix}
14
\end{bmatrix} \\
\\
\sigma = \sqrt{ 14 }
$$

Checking for singular vectors
$$
A = \begin{bmatrix}
-1 & 1 \\
1 & -2 \\
1 & 1
\end{bmatrix} \\
\\
\vec v = \begin{bmatrix}
1 \\
3
\end{bmatrix} \\
\\
A^*A=\begin{bmatrix}
3 & -2 \\
-2 & 6
\end{bmatrix} \\
\\
\\
A^*A\vec{v} = \begin{bmatrix}
3 & -2 \\
-2 & 6
\end{bmatrix} \begin{bmatrix}
1 \\
3
\end{bmatrix} = \begin{bmatrix}
-3 \\
16
\end{bmatrix} \\
\therefore \vec{v}\text{ is not a singular value of }A
$$
