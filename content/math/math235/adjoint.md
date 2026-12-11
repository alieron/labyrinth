---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/orthogonal_bases_II
next: /labyrinth/notes/math/math235/unitary_matrices

---
### Concept
#### Adjoint
- conjugate transpose of a matrix

$$
A^* = \overline{A^T}
$$

Properties
$$
\begin{align*}
1) && \text{Addition:} &&& (A+B)^* = A^* + B^* \\
\\
2) && \text{Multiplication:} &&& (AB)^* = B^*A^* \\
\\
3) && \text{Idempotent:} &&& (A^*)^* = A \\
\\
4) && \text{Scalar-Multiplcation:} &&& \forall \alpha \in \mathbb{F}, \ (\alpha A)^* = \overline{\alpha} A^*
\end{align*}
$$

[Inner product](/labyrinth/notes/math/math235/inner_product) as multiplication by adjoint
$$
\vec{w}^* \vec{v}=\begin{bmatrix}
\langle\vec{v}, \vec{w}\rangle
\end{bmatrix}
$$

Generalization to any inner product space
$$
\begin{bmatrix}
\langle\vec{x}, \vec{y}\rangle
\end{bmatrix} = [\vec{y}]_{\mathcal{B}}^*[\vec{x}]_{\mathcal{B}} \qquad \text{where }\mathcal{B}\text{ is an orthonormal basis}
$$

$$
\begin{align*}
&\text{Claim: }\begin{bmatrix}
\langle\vec{x}, \vec{y}\rangle
\end{bmatrix} = [\vec{y}]_{\mathcal{B}}^*[\vec{x}]_{\mathcal{B}} \\
\\
&\text{let }\mathcal{B}=\left\{\vec{v}_1, \ldots, \vec{v}_n\right\} \\
&\text{so }\vec{x}=x_1 \vec{v}_1+\cdots+x_n \vec{v}_n\text{ and }\vec{y}=y_1 \vec{v}_1+\cdots+y_n \vec{v}_n\\
\\
&\quad\begin{aligned}
\langle\vec{x}, \vec{y}\rangle &=\left\langle\displaystyle\sum_{i=1}^n x_i \vec{v}_i, \displaystyle\sum_{j=1}^n y_j \vec{v}_j\right\rangle \\ 
&=\displaystyle\sum_{i=1}^n \displaystyle\sum_{j=1}^n x_i \bar{y}_j\left\langle\vec{v}_i, \vec{v}_j\right\rangle & \text { (by conjugate-linearity) } \\ 
&=\displaystyle\sum_{i=1}^n x_i \overline{y_i} & \text {(since } \mathcal{B} \text { is orthonormal) }
\end{aligned} \\
&&\square
\end{align*}
$$

#### Fundemental property of adjoint
- in $\mathbb{F}^n$ with the standard inner product
- flip sides with adjoint

$$
\left\langle A\vec{v}, \vec{w}\right\rangle = \left\langle \vec{v}, A^*\vec{w}\right\rangle
$$

$$
\begin{align*}
&\text{Claim: }\left\langle A\vec{v}, \vec{w}\right\rangle = \left\langle \vec{v}, A^*\vec{w}\right\rangle \\
\\
&\quad \left\langle A\vec{v}, \vec{w}\right\rangle = \vec{w}^\ast A\vec{v} = (\vec{w}^\ast (A^*)^*) \vec{v} = (A^*\vec{w})^\ast \vec{v} = \left\langle \vec{v}, A^*\vec{w}\right\rangle \\
&&\square
\end{align*}
$$

Multiplication with adjoint
$$
P^\ast P = \begin{bmatrix}& \overline{\vec{v}_1^T} & \\ & \vdots & \\ & \overline{\vec{v}_n^T} & \end{bmatrix} \begin{bmatrix}& & \\ \vec{v}_1 & \cdots & \vec{v}_n \\ & & \end{bmatrix} = \begin{bmatrix}\left\langle \vec{v}_1, \vec{v}_1\right\rangle & \cdots & \left\langle \vec{v}_n, \vec{v}_1\right\rangle \\ \vdots & \ddots & \vdots \\ \left\langle \vec{v}_1, \vec{v}_n\right\rangle & \cdots & \left\langle \vec{v}_n, \vec{v}_n\right\rangle \end{bmatrix}
$$



### Application
Conjugate transpose
$$
\begin{bmatrix}2 & 4 \\ -i & 2 + i \end{bmatrix}^* =\begin{bmatrix}2 & i \\ 4 & 2-i \end{bmatrix} \\
\\
\begin{bmatrix}2 & 1 - i \\ 1 + i & 3 \end{bmatrix}^* = \begin{bmatrix}2 & 1 - i \\ 1 + i & 3 \end{bmatrix}
$$