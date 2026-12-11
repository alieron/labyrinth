---
tags:
  - math235/chapter6
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/singular_values
pred: "[SVD](/labyrinth/notes/math/ma1522/SVD)"
next: /labyrinth/notes/math/math235/compact_SVD

---
### Concept
$$
u_{i} = \frac{1}{\sigma_{i}} A\vec{v}
$$

![[svd_geometry.png]]

### Application
SVD of linear maps
$$
D:\mathcal{P}_2(\mathbb{F})\to\mathcal{P}_1(\mathbb{F}) \\
\left\langle p, q\right\rangle=\int_{-1}^1 p(x)q(x)\, dx \\
\\
\mathcal{B}'=\left\{\dfrac 1{\sqrt 2}, \sqrt{\dfrac 32} x, \sqrt{\dfrac 52}\left(\dfrac 32 x^2 - \dfrac 12\right)\right\} \quad\text{and}\quad \mathcal{C}'=\left\{\dfrac 1{\sqrt 2}, \sqrt{\dfrac 32} x\right\} \\
\\
\\
A = {}_{\mathcal{C}'}[D]_{\mathcal{B}'} = \begin{bmatrix}0&\sqrt3&0\\0&0&\sqrt{15}\end{bmatrix} \\
\\
A^TA = \begin{bmatrix}0&0&0\\0&3&0\\0&0&15\end{bmatrix} \\
\\
\lambda_1=15, \ \lambda_2=3, \ \lambda_3=0 \\
\vec{v}_1=\begin{bmatrix}0\\0\\1\end{bmatrix},\ \vec{v}_2=\begin{bmatrix}0\\1\\0\end{bmatrix}, \ \vec{v}_3=\begin{bmatrix}1\\0\\0\end{bmatrix} \\
\\
\sigma_1=\sqrt{15}, \ \sigma_2=\sqrt3, \ \sigma_3=0 \\
\\
\vec{u}_1 = \dfrac{1}{\sigma_1} A\vec{v}_1 = \begin{bmatrix}0\\1\end{bmatrix} \quad\text{and}\quad \vec{u}_2 = \dfrac{1}{\sigma_2} A\vec{v}_2 = \begin{bmatrix}1\\0\end{bmatrix} \\
\\
\\
V = \begin{bmatrix}0&0&1\\0&1&0\\1&0&0\end{bmatrix} \quad\text{and}\quad U = \begin{bmatrix}0&1\\1&0\end{bmatrix} \\
A = U\begin{bmatrix}\sqrt{15}&0&0\\0&\sqrt{3}&0\end{bmatrix} V^T
$$