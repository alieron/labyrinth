---
tags:
  - math235/chapter6
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/SVD_II
next: /labyrinth/notes/math/math235/low_rank_SVD

---
### Concept
#### Compact [SVD](/labyrinth/notes/math/math235/SVD_II)
- (6.4.1)
- skip zero rows to reduce computation

$$
A = U_r \Sigma_r V_r^*
$$

Value-wise SVD
- (6.4.3)

$$
\begin{align*}
&A=U_r\Sigma_r V_r^*, \ \Sigma_r=\begin{bmatrix}\sigma_1 & 0 & 0 \\ 0 & \ddots & 0 \\ 0 & 0 & \sigma_r\end{bmatrix} \\
\\
&\quad \begin{aligned}
A &= U_r\Sigma_r V_r^* \\
&= \begin{bmatrix}\vec{u}_1 & \cdots & \vec{u}_r\end{bmatrix} \begin{bmatrix}\sigma_1 & 0 & 0 \\ 0 & \ddots & 0 \\ 0 & 0 & \sigma_r\end{bmatrix} \begin{bmatrix}\vec{v}_1^* \\ \vdots \\ \vec{v}_r^*\end{bmatrix} \\
&= \begin{bmatrix}\sigma_1\vec{u}_1 & \cdots & \sigma_r\vec{u}_r\end{bmatrix} \begin{bmatrix}\vec{v}_1^* \\ \vdots \\ \vec{v}_r^*\end{bmatrix} \\
&= \sigma_1 \vec{u}_1 \vec{v}_1^* + \cdots + \sigma_r \vec{u}_r \vec{v}_r^*
\end{aligned}
\end{align*}
$$

#### Outer product
$$
\vec{v}\vec{w}^*
$$

Outer product has rank at most 1
$$
\vec{v},\vec{w}\neq \vec{0}\implies\vec{v}\vec{w}^* = \begin{bmatrix}
\overline{w_{1}}\vec{v} & \overline{w_{2}}\vec{v} & \dots & \overline{w_{n}}\vec{v}
\end{bmatrix} \\
\\
\operatorname{Range}(\vec{v}\vec{w}^*) = \operatorname{span}\{ \vec{v} \}
$$

### Application
Compact SVD
$$
A = \begin{bmatrix}1&2&-1\\2&4&-2\\-1&-2&1\\i&2i&-i\end{bmatrix} = U\begin{bmatrix}\sqrt{42}&0 &0\\0&0 &0\\0&0 &0\\0&0 &0\end{bmatrix}V^* \\
\\
U = \begin{bmatrix}-\dfrac{1}{\sqrt 7} & \dfrac{i}{\sqrt 2} & \dfrac{1}{\sqrt 6} & -\dfrac{2}{\sqrt{21}} \\ \dfrac{-2}{\sqrt 7} & 0 & 0 & \dfrac{3}{\sqrt{21}} \\ \dfrac{1}{\sqrt 7} & 0 & \dfrac{2}{\sqrt 6} & \dfrac{2}{\sqrt{21}} \\ -\dfrac{i}{\sqrt 7} & \dfrac{1}{\sqrt 2} & \dfrac{i}{\sqrt 6} & -\dfrac{2i}{\sqrt{21}}\end{bmatrix} \quad\text{and}\quad V = \begin{bmatrix}-\dfrac{1}{\sqrt 6} & \dfrac{1}{\sqrt 2} & -\dfrac{1}{\sqrt 3} \\ -\dfrac{2}{\sqrt 6} & 0 & \dfrac{1}{\sqrt 3} \\ \dfrac{1}{\sqrt6} & \dfrac{1}{\sqrt 2} & \dfrac{1}{\sqrt 3}\end{bmatrix} \\
\\
\\
\Sigma_r = \begin{bmatrix}\sqrt{42}\end{bmatrix}, \quad U_r = \dfrac{1}{\sqrt 7} \begin{bmatrix}-1\\-2\\1\\-i\end{bmatrix} \quad\text{and}\quad V_r = \dfrac{1}{\sqrt 6}\begin{bmatrix}-1\\-2\\1\end{bmatrix} \\
\\
\begin{aligned}
A &= \begin{bmatrix}-\dfrac{1}{\sqrt 7}\\-\dfrac{2}{\sqrt 7}\\\dfrac{1}{\sqrt 7}\\-\dfrac{i}{\sqrt 7}\end{bmatrix} \begin{bmatrix}\sqrt{42}\end{bmatrix} \begin{bmatrix}-\dfrac{1}{\sqrt 6} & -\dfrac{2}{\sqrt 6} & \dfrac{1}{\sqrt 6}\end{bmatrix} \\
&= \sigma_1\vec{u}_1\vec{v}_1^*
\end{aligned}
$$

Outerproduct
$$
\vec{v}=\begin{bmatrix}
0 \\
-1 \\
-4
\end{bmatrix},\ \vec{w}=\begin{bmatrix}
1 \\
5 \\
3
\end{bmatrix} \\
\\
\begin{aligned}
\vec{v}\vec{w}^* &= \begin{bmatrix}
0 \\
-1 \\
-4
\end{bmatrix}\begin{bmatrix}
1 & 5 & 3
\end{bmatrix} \\
&= \begin{bmatrix}
0 & 0 & 0 \\
-1 & -5 & -3 \\
-4 & -20 & -12
\end{bmatrix}
\end{aligned}
$$
