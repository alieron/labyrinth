---
tags:
  - math235/chapter4
  - math/linear_algebra
complete: false
prev: /labyrinth/notes/math/math235/norm
next: /labyrinth/notes/math/math235/adjoint
pred: "[orthogonal bases](/labyrinth/notes/math/ma1522/orthogonal_bases)"
---
### Concept
#### Orthogonal basis
- basis where each vector is [orthogonal to each other](/labyrinth/notes/math/math235/orthogonality_II#Orthogonality)

$$
\{ \vec{v}_{1},\dots,\vec{v}_{k} \} \text{ is orthogonal} \iff \forall i,j, \ 0\leq i<j\leq k, \quad \left\langle \vec{v}_{i},\vec{v}_{j} \right\rangle = 0
$$

Orthogonal set is linearly independent
$$
\begin{align*}
&\text{Claim: }\{\vec{v}_1,\ldots,\vec{v}_k\}\text{ is orthogonal}\land \forall i, \ v_{i}\neq \vec{0} \implies \{\vec{v}_1,\ldots,\vec{v}_k\} \text{ is linearly independent} \\
\\
&\text{Suppose }t_{1}\vec{v}_{1} + \dots + t_{k}\vec{v}_{k} = \vec{0}\text{ and choosing }i \in \{ 1,\dots,k \} \\
\\
&\quad\begin{aligned}[t]
0 &= \left\langle \vec{0}, \vec{v}_{i} \right\rangle && \text{(Zero vector is orthogonal to all vectors)} \\
&= \left\langle t_{1}\vec{v}_{1} + \dots + t_{i}\vec{v}_{i} + \dots + t_{k}\vec{v}_{k}, \vec{v}_{i} \right\rangle \\
&= t_{1}\underbrace{ \left\langle \vec{v}_{1},\vec{v}_{i} \right\rangle }_{ 0 } + \dots + t_{i}\left\langle \vec{v}_{i},\vec{v}_{i} \right\rangle + \dots + t_{k}\underbrace{ \left\langle \vec{v}_{k},\vec{v}_{i} \right\rangle }_{ 0 } && \text{(Linearity in first arg)}\\
&= t_{i}\left\langle \vec{v}_{i},\vec{v}_{i} \right\rangle && \text{(Orthogonality)} \\
\end{aligned} \\
\\
&\quad\begin{aligned}
\vec{v}_{i}\neq \vec{0} \implies t_{i} = 0
\end{aligned}\\
\\
&\therefore \{\vec{v}_1,\ldots,\vec{v}_k\}\text{ is linearly independent} \\
&& \square
\end{align*}
$$

Coordinates relative to orthogonal bases
$$
\begin{align*}
&\mathcal{B}=\{\vec{v}_1,\ldots,\vec{v}_n\} \text{ is a basis for }V, \ \vec{x}= x_{1}\vec{v}_{1}+\dots+x_{n}\vec{v}_{n} \in V \\
\\
&\text{Claim 1: }\mathcal{B}\text{ is orthogonal} \implies x_i = \frac{\left\langle \vec{x}, \vec{v}_i\right\rangle}{\left\langle \vec{v}_i, \vec{v}_i\right\rangle} \\
\\
&\quad\begin{aligned}[t]
\left\langle \vec{x}, \vec{v}_i\right\rangle &= \left\langle x_1\vec{v}_1+\cdots+x_n\vec{v}_n, \vec{v}_i\right\rangle \\
&= x_1\underbrace{ \left\langle \vec{v}_1, \vec{v}_i\right\rangle }_{ 0 } + \cdots + x_i\left\langle \vec{v}_i, \vec{v}_i\right\rangle + \cdots + x_n\underbrace{ \left\langle \vec{v}_n, \vec{v}_i\right\rangle }_{ 0 } && \text{(Linearity in first arg)} \\
&= x_i\left\langle \vec{v}_i, \vec{v}_i\right\rangle && \text{(Orthogonality)}
\end{aligned} \\
\\
&\quad\mathcal{B}\text{ is linearly independent} \implies \left\langle \vec{v}_i, \vec{v}_i\right\rangle\neq 0 \\
\\
&\therefore x_i = \frac{\left\langle \vec{x}, \vec{v}_i\right\rangle}{\left\langle \vec{v}_i, \vec{v}_i\right\rangle} \\
&& \square \\
\\
\\
&\text{Claim 2: }\mathcal{B}\text{ is orthonormal} \implies x_i = \left\langle \vec{x}, \vec{v}_i\right\rangle \\
\\
&\quad\begin{aligned}[t]
\mathcal{B}\text{ is orthonormal} &\implies \forall i, \  \left\langle \vec{v}_{i}, \vec{v}_{i} \right\rangle =  1 \\
&\implies x_i = \frac{\left\langle \vec{x}, \vec{v}_i\right\rangle}{\left\langle \vec{v}_i, \vec{v}_i\right\rangle} = \frac{\left\langle \vec{x}, \vec{v}_i\right\rangle}{1} = \left\langle \vec{x}, \vec{v}_i\right\rangle
\end{aligned} \\
&& \square
\end{align*}
$$

Simple way to find [coordinate vectors](/labyrinth/notes/math/math235/change_of_coordinates#Coordinate_vector)
$$
[\vec{x}]_{\mathcal{B}} = \begin{bmatrix}
x_{1} \\
\vdots \\
x_{n}
\end{bmatrix} = \begin{bmatrix}
\dfrac{\left\langle \vec{x}, \vec{v}_1\right\rangle}{\left\langle \vec{v}_1, \vec{v}_1\right\rangle} \\
\vdots \\
\dfrac{\left\langle \vec{x}, \vec{v}_n\right\rangle}{\left\langle \vec{v}_n, \vec{v}_n\right\rangle}
\end{bmatrix}
$$
> notice its just the scalar multiple of [projecting](/labyrinth/notes/math/math235/orthogonality_II#Projection) the vector onto each basis vector

#### [Projection](/labyrinth/notes/math/math235/orthogonality_II#Projection) onto [subspaces](/labyrinth/notes/math/math235/subspaces_II)
$$
W = \operatorname{span}(\{ \vec{w}_{1},\dots \vec{w}_{k} \}) \land \{ \vec{w}_{1},\dots \vec{w}_{k} \}\text{ is orthogonal} \\
\\
\operatorname{proj}_{W}(\vec{v}) = \operatorname{proj}_{\vec{w}_{1}}(\vec{v}) + \dots + \operatorname{proj}_{\vec{w}_{k}}(\vec{v})
$$

[Gram-Schmidt Orthogonalization](/labyrinth/notes/math/ma1522/orthogonal_projection#^e84898)
- constructing the next orthogonal vector by subtracting the projection of all previous vectors

$$
\{{\color{red} \vec{v}_1 },{\color{blue} \vec{v}_2 },{\color{green} \vec{v}_{3} },\dots,{\color{violet} \vec{v}_k }\}\text{ is a basis} \\
\\
\begin{aligned}
\vec{w}_{1} &= {\color{red} \vec{v}_1 } \\
\vec{w}_{2} &= {\color{blue} \vec{v}_2 } - \operatorname{proj}_{\vec{w}_{1}}({\color{blue} \vec{v}_2 }) &&= {\color{blue} \vec{v}_2 } - \frac{\left\langle {\color{blue} \vec{v}_2 },\vec{w}_{1} \right\rangle}{\left\langle \vec{w}_{1},\vec{w}_{1} \right\rangle}\vec{w}_{1} \\
\vec{w}_{3} &= {\color{green} \vec{v}_3 } -\operatorname{proj}_{\vec{w}_{1}}({\color{green} \vec{v}_{3} }) - \operatorname{proj}_{\vec{w}_{2}}({\color{green} \vec{v}_{3} }) &&= {\color{green} \vec{v}_3 } - \frac{\left\langle {\color{green} \vec{v}_3 },\vec{w}_{1} \right\rangle}{\left\langle \vec{w}_{1},\vec{w}_{1} \right\rangle}\vec{w}_{1} - \frac{\left\langle {\color{green} \vec{v}_3 },\vec{w}_{1} \right\rangle}{\left\langle \vec{w}_{1},\vec{w}_{1} \right\rangle}\vec{w}_{1} \\
&\vdots\\
\vec{w}_{k} &= {\color{violet} \vec{v}_k } - \operatorname{proj}_{\vec{w}_{1}}({\color{violet} \vec{v}_k }) - \operatorname{proj}_{\vec{w}_{2}}({\color{violet} \vec{v}_k }) - \dots - \operatorname{proj}_{\vec{w}_{k-1}}({\color{violet} \vec{v}_k })
\end{aligned} \\
\\
\{ \vec{w}_{1}, \vec{w}_{2},\vec{w}_{3},\dots,\vec{w}_{k} \}\text{ is an orthogonal basis}
$$

#### Orthogonal complement
- (4.6.3)

$$
W \subset V \\
\\
W^\perp = \{\vec{v} \in V: \left\langle \vec{v}, \vec{w}\right\rangle = 0 \text{ for all } \vec{w} \in W\}
$$

$$
\operatorname{dim}(V) = \operatorname{dim}(W)+\operatorname{dim}(W^\perp) \\
\\
(W^\perp)^\perp = W
$$

Complement is a subspace
- (4.6.4(a))

$$
\begin{align*}
&\text{Claim: }W^\perp \text{ is a subspace of }V \\
\\
&1) \ \vec{0}\in W^\perp \\
& \quad \forall \vec{w} \in W, \ \left\langle \vec{0},\vec{w} \right\rangle = 0 \implies \vec{0} \in W^\perp \\
\\
&2) \ \vec{u},\vec{v}\in W^\perp, \ a \in \mathbb{F} \implies a\cdot\vec{u}+\vec{v}\in W^\perp \\
&\quad \begin{aligned}
&\vec{u},\vec{v}\in W^\perp \implies \forall \vec{w} \in W, \ \left\langle \vec{u},\vec{w} \right\rangle = 0 \land \left\langle \vec{v}, \vec{w} \right\rangle = 0 \\
\\
&\begin{aligned}[t]
\left\langle a\cdot\vec{u}+\vec{v}, \vec{w} \right\rangle &= a\left\langle \vec{u},\vec{w} \right\rangle + \left\langle \vec{v},\vec{w} \right\rangle && \text{(Linearity in first arg)} \\
&= a\cdot 0 + 0 = 0
\end{aligned} \\
\\
&\therefore a\cdot\vec{u}+\vec{v}\in W^\perp
\end{aligned} \\
&& \square
\end{align*}
$$

Subspace and orthogonal complement is the zero vector
- (4.6.4(b))

$$
\begin{align*}
&\text{Claim: }W \cap W^\perp = \{\vec{0} \} \\
\\
&\text{Suppose }\vec{v} \in W \cap W^\perp \\
&\quad \text{then }\vec{v} \in W \land \vec{v} \in W^\perp \\
&\quad\begin{aligned}[t]
\left\langle  \vec{v},\vec{v} \right\rangle = 0 \implies \vec{v} = \vec{0} && \text{(Positive Definiteness)}
\end{aligned} \\
\\
&\therefore W \cap W^\perp = \{\vec{0} \} \\
&&&\square
\end{align*}
$$

Orthogonal decomposition
- (4.6.8)

$$
\begin{align*}
&\text{Claim: }\vec{v} \in V, \ \vec{p} \in W, \ \vec{r} \in W^\perp, \quad \vec{v} = \vec{p} + \vec{r} \\
\\
&\text{Suppose }\{\vec{w}_1,\ldots,\vec{w}_k,\vec{n}_1,\ldots,\vec{n}_l\}\text{ is a basis for }V \\
&\text{then }\vec{v} = \underbrace{ \sum_{i=1}^k a_i \vec{w}_i }_{ \vec{p} } + \underbrace{ \sum_{j=1}^l b_j \vec{n}_j }_{ \vec{r} } \\
\\
&\quad \begin{aligned}
&\text{suppose }\vec{v} = \vec{p}_{1} + \vec{r}_{1} \text{ as well} \\
& \vec{0} = \vec{v} - \vec{v} = (\vec{p} + \vec{r}) - (\vec{p}_{1} + \vec{r}_{1}) = (\vec{p} - \vec{p}_{1})+(\vec{r} - \vec{r}_{1}) \\
& \begin{aligned}
(\vec{p} - \vec{p}_{1}) = -(\vec{r} - \vec{r}_{1}) \land (\vec{p} - \vec{p}_{1}) \in W \land -(\vec{r} - \vec{r}_{1}) \in W^\perp &\implies (\vec{p} - \vec{p}_{1}), -(\vec{r} - \vec{r}_{1}) \in W\cap W^\perp \\
&\implies (\vec{p} - \vec{p}_{1})=\vec{0} \land -(\vec{r} - \vec{r}_{1}) = \vec{0} && \text{(Intersection is zero vector)}
\end{aligned} \\
&\therefore \vec{p}=\vec{p}_1, \ \vec{r}=\vec{r}_1 \\
\\
&\therefore \ \vec{p}, \vec{r}\text{ are unique} \\
&&\square
\end{aligned}
\end{align*}
$$

$$
\vec{p} = \operatorname{proj}_{W}(\vec{v}) \\
\\
\vec{r} = \operatorname{proj}_{W^\perp}(\vec{v})
$$

### Application
Finding an orthogonal basis
$$
\text{given }\vec{x} = \begin{bmatrix}
1 \\
i
\end{bmatrix}\text{ find }\vec{y}\text{ such that }\{ \vec{x},\vec{y} \}\text{ is an orthogonal basis} \\
\\
\vec{y} = \begin{bmatrix}
a \\
b
\end{bmatrix}\\
\\
\left\langle \vec{x},\vec{y} \right\rangle = \overline{a} + i \cdot\overline{b} = 0 \\
\\
\text{by inspection: }a = 1, \ b = -i \text{ is a solution} \\
\\
\vec{y} = \begin{bmatrix}
1 \\
-i
\end{bmatrix}
$$