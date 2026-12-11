---
tags:
  - math235/chapter6
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/compact_SVD
next: /labyrinth/notes/math/math235/pseudoinverse

---
### Concept
#### Low rank SVD
- (6.4.5)
- truncation to a smaller rank
$$
A=U_r\Sigma_r V_r^* \implies k \leq r, \ A_k = \sigma_1 \vec{u}_1 \vec{v}_1^* + \cdots + \sigma_k \vec{u}_k \vec{v}_k^* \\
\\
A_{k}=U\Sigma_k V^* \approx A=U\Sigma V^*
$$
> thats why we sort the singular values in decreasing order, so we can truncate the less significant ones first

Rank of the truncated matrix
- (6.4.6(b))

$$
\begin{aligned}
&\text{Claim: }\operatorname{rank}(A_{k}) = k \\
\\

\end{aligned}
$$

[Distance](/labyrinth/notes/math/math235/norm#Distance) is smaller than the sum truncated singular values
- (6.4.6(c))
- using the norm induced by the [frobenius inner product](/labyrinth/notes/math/math235/inner_product#^9b6bf6), $\left\lVert A \right\rVert = \sqrt{ \operatorname{tr}(A*A) }$

$$
\begin{align*}
&\text{Claim: }\left\lVert A-A_k \right\rVert\leq\sum_{i=k+1}^r \sigma_i \\
\\
&\quad\begin{aligned}
\left\lVert A-A_k \right\rVert &= \left\lVert \sum_{i=1}^{r} \sigma_i \vec{u}_i \vec{v}_i^* - \sum_{i=1}^{k} \sigma_i \vec{u}_i \vec{v}_i^* \right\rVert \\
&= \left\lVert \sum_{i=k+1}^{r} \sigma_i \vec{u}_i \vec{v}_i^* \right\rVert \\
&\leq \sum_{i=k+1}^{r} |\sigma_{i}| \left\lVert \vec{u}_i \vec{v}_i^* \right\rVert && \text{(Triangle inequality)} \\
&= \sum_{i=k+1}^{r} \sigma_{i} \operatorname{tr}( (\vec{u}_i \vec{v}_i^*)^*  \vec{u}_i \vec{v}_i^*) \\
&= \sum_{i=k+1}^{r} \sigma_{i} \operatorname{tr}( \vec{v}_i \vec{u}_i^*  \vec{u}_i \vec{v}_i^*) \\
&= \sum_{i=k+1}^{r} \sigma_{i} \operatorname{tr}( \vec{v}_i \vec{v}_i^*) && \text{(}\vec{u}_i^* \vec{u}_i = \left\langle \vec{u}_i, \vec{u}_i\right\rangle=1\text{)} \\
&= \sum_{i=k+1}^{r} \sigma_{i} \operatorname{tr}( \vec{v}_i^* \vec{v}_i) && \text{(}\operatorname{tr}(AB)=\operatorname{tr}(BA)\text{)} \\
&= \sum_{i=k+1}^{r} \sigma_{i} && \text{(}\vec{v}_i^*\vec{v}_i=\left\langle \vec{v}_i, \vec{v}_i\right\rangle=1\text{)} \\
\end{aligned} \\
&&\square
\end{align*}
$$
> if we keep the truncated values small, then the distance will be small

#### Eckart-Young Theorem
- (6.4.7)
- the truncated matrix is closer than any other
- similar to the ideas of [least square approximation](/labyrinth/notes/math/ma1522/least_square_approximation)
$$
\operatorname{rank}(B) = k \implies \left\lVert  A-B \right\rVert \geq \left\lVert A-A_{k} \right\rVert
$$

### Application
Precise distance
$$
\left\lVert A-A_k \right\rVert =\sqrt{\sum_{i=k+1}^r \sigma_i^2} \\
\\
\\
\begin{aligned}
\langle u_iv_i^*,u_jv_j^*\rangle
&=\operatorname{tr}\bigl(v_i u_i^*u_jv_j^*\bigr)\\
&=(u_i^*u_j)\operatorname{tr}(v_iv_j^*)\\
&=(u_i^*u_j)(v_j^*v_i) \\
&= \begin{cases}
1 & i=j \\
0 & i\neq j
\end{cases}
\end{aligned} \\
\\
\begin{aligned}
\left\lVert A-A_k \right\rVert^{2} &= \left\lVert \sum_{i=k+1}^{r} \sigma_i \vec{u}_i \vec{v}_i^* \right\rVert^{2} \\
&= \sum_{i=k+1}^{r} \sigma_{i}^{2} \underbrace{ \left\lVert \vec{u}_i \vec{v}_i^* \right\rVert^{2} }_{ 1 } && \text{(Pythagorean theorem)} \\
&= \sum_{i=k+1}^{r} \sigma_{i}^{2}
\end{aligned} \\
\\
\\
\text{note: }\quad
\begin{aligned}[t]
\sum_{i=k+1}^{r} \sigma_{i}^{2} &= \left\lVert \Sigma-\Sigma_k \right\rVert^{2} \\
\\
\left\lVert A-A_k \right\rVert^{2} &= \left\lVert U(\Sigma-\Sigma_k)V^* \right\rVert^{2} \\
\therefore \left\lVert \Sigma-\Sigma_k \right\rVert^{2} &= \left\lVert U(\Sigma-\Sigma_k)V^* \right\rVert^{2} 
\end{aligned}
$$
> note that multiplication by unitary matricies preserves the frobenius inner product

Rank 1 approximation
$$
A = \begin{bmatrix} 1 & 1 & 3 \\ 2 & -1 & 0 \\ 1 & 1 & -3\end{bmatrix} \\
\\
\left\langle \begin{bmatrix}
1 \\
2 \\
1
\end{bmatrix},\begin{bmatrix}
1 \\
-1 \\
1
\end{bmatrix} \right\rangle = 1-2+1 = 0 \\
\\
\left\langle \begin{bmatrix}
1 \\
2 \\
1
\end{bmatrix},\begin{bmatrix}
3 \\
0 \\
-3
\end{bmatrix} \right\rangle = 3+0-3 = 0 \\
\\
\left\langle \begin{bmatrix}
1 \\
-1 \\
1
\end{bmatrix},\begin{bmatrix}
3 \\
0 \\
-3
\end{bmatrix} \right\rangle = 3 +0 -3 = 0 \\
\\
\therefore A\text{ is orthogonal} \implies A^TA\text{ is diagonal} \\
\\
\\
A^TA = \begin{bmatrix}
6 & 0 & 0 \\
0 & 3 & 0 \\
0 & 0 & 18
\end{bmatrix} \\
\\
\sigma_{1} = \sqrt{ 18 }, \ \sigma_{2} = \sqrt{ 6 }, \ \sigma_{3} = \sqrt{ 3 } \\
\vec{v}_{1} = \begin{bmatrix}
0 \\
0 \\
1
\end{bmatrix}, \ \vec{v}_{2} = \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix}, \ \vec{v}_{3} = \begin{bmatrix}
0 \\
1 \\
0
\end{bmatrix} \\
\\
\text{rank 1 approximation:} \\
\\
\vec{u}_{1} = \frac{1}{\sigma_{1}}A\vec{v}_{1}= \frac{1}{\sqrt{ 18 }}\begin{bmatrix}
3 \\
0 \\
-3
\end{bmatrix} \\
\\
A_{1} = \sigma_{1}\vec{u}_{1}\vec{v}_{1}^T = \sqrt{ 18 }\cdot\frac{1}{\sqrt{ 18 }}\begin{bmatrix}
3 \\
0 \\
-3
\end{bmatrix}\begin{bmatrix}
0 & 0 & 1
\end{bmatrix} = \begin{bmatrix}
0 & 0 & 3 \\
0 & 0 & 0 \\
0 & 0 & -3
\end{bmatrix}
$$