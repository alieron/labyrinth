---
tags:
  - math235/chapter5
  - math/linear_algebra
complete: false
next: /labyrinth/notes/math/math235/singular_values
prev: /labyrinth/notes/math/math235/spectral_theorem

---
### Concept
#### Gram matrix
- (5.7.1)
- [inner product](/labyrinth/notes/math/math235/inner_product) as a matrix

$$
\mathcal{B} = \{\vec{g}_1,\ldots,\vec{g}_n\} \\
\\
\left\langle \vec{v}, \vec{u}\right\rangle = [\vec{u}]_\mathcal{S}^*\ A\ [\vec{v}]_\mathcal{S} \\
\\
A = \begin{bmatrix}\left\langle \vec{g}_1, \vec{g}_1\right\rangle & \left\langle \vec{g}_2, \vec{g}_1\right\rangle & \cdots & \left\langle \vec{g}_n, \vec{g}_1\right\rangle \\ \vdots & \vdots & \ddots & \vdots \\ \left\langle \vec{g}_1, \vec{g}_n\right\rangle & \left\langle \vec{g}_2, \vec{g}_n\right\rangle & \cdots & \left\langle \vec{g}_n, \vec{g}_n\right\rangle \end{bmatrix}
$$

Properties
$$
\begin{align*}
1) && \text{Conjugate Symmetry:} &&& \left\langle \vec{v},\vec{w} \right\rangle = \overline{\left\langle \vec{w},\vec{v} \right\rangle} \implies A\text{ is self-adjoint} \\
\\
2) && \text{Linearity in first arg:} &&& \left\langle \alpha \vec{v} + \vec{u}, \vec{w} \right\rangle = \alpha\left\langle \vec{v},\vec{w} \right\rangle + \left\langle \vec{u},\vec{w} \right\rangle \implies A\text{ implements the inner product}\\
\\
3) && \text{Positive Definiteness:} &&& \begin{aligned}[t]
&\left\langle \vec{v},\vec{v} \right\rangle \geq 0 \\
&\left\langle \vec{v},\vec{v} \right\rangle = 0 \iff \vec{v} = \vec{0}
\end{aligned} \implies A\text{ is positive definite}
\end{align*}
$$

Standard inner product
$$
\left\langle \vec{v}, \vec{u}\right\rangle = [\vec{u}]_\mathcal{S}^* \ I\ [\vec{v}]_\mathcal{S}
$$