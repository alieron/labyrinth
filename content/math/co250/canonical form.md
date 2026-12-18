---
tags:
  - co250/chapter2
  - math/optimization
  - lang/octave
complete: false
next: /labyrinth/notes/math/co250/simplex_algorithm
prev: /labyrinth/notes/math/co250/standard_equality_form

---
### Summary
[SEF](/labyrinth/notes/math/co250/standard_equality_form) to canonical form
$$
\begin{gather*}
\begin{array}{cc}
\text{SEF} & \text{Canonical} \\
\max\left\{c^Tx:Ax=b,x\ge0\right\} & \max\left\{\bar{c}^{T}x+\bar{z}:\bar{A}x=\bar{b}, \ x\geq 0 \right\}
\end{array} \\
\\
\bar{A} = A_{B}^{-1}A \\
\\
\bar{b} = A_{B}^{-1}b \\
\\
y=(A_B^T)^{-1}c_B \\
\\
\bar{c}_{B}^{T} = c^T - y^TA \\
\\
\bar{z} = y^Tb
\end{gather*}
$$

Row reduction as canonical form conversion
$$
\left(
\begin{array}{c|c|c|c}
1&-c_B^T&-c_N^T&0\\ \hline
0&A_B&A_N&b
\end{array}
\right)
\xrightarrow{\mathrm{RREF}}
\left(
\begin{array}{c|c|c|c}
1&0^T&-\bar c_N^T&\bar z\\ \hline
0&I&\bar A_N&\bar b
\end{array}
\right)
$$

### Concept
#### Basis
- a linearly independent square matrix
- same as traditional definition in linear algebra

$$
B\text{ is a basis} \iff A_{B}\text{ is square}\land A_{B}\text{ is non-singluar}
$$
> a non-singular matrix is one with [independent](/labyrinth/notes/math/ma1522/linear_independence) columns

$$
A_{m\times n}\text{ has at most }\binom{n}{m}\text{ bases}
$$

Basic variables
- basic variables are the ones corresponding to the independent columns

$$
\begin{align*}
&\text{for basis }B\text{ of }A \\
\\
& x_{j} \begin{cases}
\text{is a basic variable} & j \in B \\
\text{is a non-basic variable} & j \not\in B
\end{cases}
\end{align*}
$$

Basic solution
$$
\begin{align*}
&x\text{ is a basic solution for basis }B \iff \\
\\
1)& \quad Ax=b \\
2)& \quad x_{j} = 0, \ \forall j \not\in B
\end{align*}
$$
> non-basic variables are zero
> basic solutions are feasible if all values are non-negative

Uniqueness of basic solution
$$
\begin{gather*}
\begin{aligned}
b &= Ax \\
&= \sum_jA_jx_j \\
&= \sum_{j\in B}A_jx_j+\sum_{j\notin B}A_j\underbrace{x_j}_{=0} \\
&= \sum_{j\in B}A_jx_j \\
&= A_{B}x_{B}
\end{aligned} \\
\\
\begin{aligned}
B\text{ is a basis} &\implies A_{B}\text{ is non-singular} \\
&\implies A_{B}^{-1}\text{ exists}
\end{aligned} \\
\\
\therefore x_{B} = A_{B}^{-1}b
\end{gather*}
$$
> essentially [inverse of square matrices](/labyrinth/notes/math/ma1522/inverse_of_square_matrices)

#### Canonical form
- every LP has a canonical form
- choose basic variables that form an identity matrix, basic solution is visible at a glance(might not be feasible)

$$
\begin{align*}
& P: \ \max\left\{\bar{c}^{T}x+\bar{z}:\bar{A}x=\bar{b}, \ x\geq 0 \right\} \\
\\
& P\text{ is in canonical form for }B \iff \\
\\
1) & \quad \bar{A}_{B} = I \\
2) & \quad \bar{c}_{B} = 0
\end{align*}
$$
> objective function is free from basic variables, so we can see how the objective function would change independent of them


Converting to canonical form
1. make basic submatrix an identity

$$
\begin{gather*}
Ax = b \quad \Longrightarrow \quad \bar{A}x = \bar{b}, \quad \bar{A}_{B} = I \\
\\
\underbrace{A_B^{-1}A}_{\bar{A}}x = \underbrace{A_B^{-1}b}_{\bar{b}}
\end{gather*}
$$

2. remove basic variables from the objective function

$$
\begin{gather*}
z = c^Tx \quad \Longrightarrow \quad z =\bar{c}^Tx  + \bar{z}, \quad \bar{c}_{B} = 0 \land \bar{z}\text{ is a constant} \\
\\
y=(A_B^T)^{-1}c_B \\
\\
z=\underbrace{\left(c^{T}-y^{T}A\right)}_{\bar{c}^{T}}x+\underbrace{y^{T}b}_{\bar{z}}
\end{gather*}
$$

$$
\begin{align*}
0^T = \bar{c}_{B}^T &= c_{B}^T-y^TA_{B} \\
y^TA_{B} &= c_{B}^T \\
A_{B}^T y&= c_{B} \\
y &= (A_{B}^T)^{-1}c_{B}
\end{align*}
$$

[Row reduction](/labyrinth/notes/math/ma1522/gaussian_elimination)
TODO ^8cada7
$$
\begin{gather*}
\begin{aligned}
Ax &= b \\
A_{B}x_{B} + A_{N}x_{N} &= b \\
x_{B} + A_{B}^{-1}A_{N}x_{N} &= A_{B}^{-1}b \\
\underbrace{ \begin{bmatrix} \underbrace{ I }_{ \bar{A}_{B} } & \underbrace{ A_{B}^{-1}A_{N} }_{ \bar{A} _{N} } \end{bmatrix} }_{ \bar{A} }\begin{bmatrix} x_{B} \\ x_{N} \end{bmatrix} &= A_{B}^{-1}b \\
A_{B}^{-1}\underbrace{ \begin{bmatrix} A_{B} & A_{N} \end{bmatrix} }_{ A }\underbrace{ \begin{bmatrix} x_{B} \\ x_{N} \end{bmatrix} }_{ x } &= \underbrace{ A_{B}^{-1}b }_{ \bar{b} }
\end{aligned} \\
\\
\left(\begin{array}{c|c} A_{B} & A_{N} & b \end{array}\right)\xrightarrow{RREF}\left(\begin{array}{c|c} I & \bar{A}_{N} & \bar{b} \end{array}\right)
\end{gather*}
$$

$$
\begin{gather*}
\begin{aligned}
z-c_B^Tx_B-c_N^Tx_N&=0\\
A_Bx_B+A_Nx_N&=b \\
\\
\begin{bmatrix}
1 & -c_{B}^T & -c_{B}^T \\
0 & A_{B} & A_{N}
\end{bmatrix}\begin{bmatrix}
z \\
x_{B} \\
x_{N}
\end{bmatrix}&= \begin{bmatrix}
0 \\
b
\end{bmatrix}
\end{aligned} \\
\\
z-\underbrace{(c_B^T-c_B^T)}_{0^T}x_B -\underbrace{\left(c_N^T-c_B^TA_B^{-1}A_N\right)}_{\bar c_N^T}x_N = \underbrace{c_B^TA_B^{-1}b}_{\bar z} \\ \\ z-\underbrace{ 0^T }_{ \bar{c}_{B}^T }x_B-\bar c_N^Tx_N=\bar z \\ c^Tx+\begin{bmatrix} 0^T & -\bar c_N^T \end{bmatrix}\begin{bmatrix} x_{B} \\ x_{N} \end{bmatrix}=\bar z \\ \begin{bmatrix} c_{B}^T & c_N^T \end{bmatrix}\begin{bmatrix} x_{B} \\ x_{N} \end{bmatrix}+\begin{bmatrix} 0^T & -\bar c_N^T \end{bmatrix}\begin{bmatrix} x_{B} \\ x_{N} \end{bmatrix}=\bar z \\
\\
\left(
\begin{array}{c|c|c|c}
1&-c_B^T&-c_N^T&0\\ \hline
0&A_B&A_N&b
\end{array}
\right)
\xrightarrow{\mathrm{RREF}}
\left(
\begin{array}{c|c|c|c}
1&0^T&-\bar c_N^T&\bar z\\ \hline
0&I&\bar A_N&\bar b
\end{array}
\right)
\end{gather*}
$$
> this is the idea behind the [simplex tableau](/labyrinth/notes/math/co250/simplex_algorithm#Simplex_tableau)


$$
\left(\begin{array}{c|c} A_{B}^T & c_{B} \end{array}\right)\xrightarrow{RREF}\left(\begin{array}{c|c} I & y \end{array}\right) \\
\\
\left(\begin{array}{c|c} c_{B}^T \\ \hline A_{B} \end{array}\right)\xrightarrow{RREF}\left(\begin{array}{c|c} y^T \\ \hline I \end{array}\right)
$$

### Application
Finding a basic solution
$$
\begin{gather*}
\begin{array}{c} \begin{array}{cccc}\color{red}{1}&\color{red}{2} &\color{red}{3}\;\; &\color{red}{4}\; \end{array} \\ 
\underbrace { \begin{pmatrix} 1 & 0 & 1 & -1 \\ 0 & 1 & 1 & 1 \end{pmatrix} }_{A}
\end{array} x = \underbrace { \begin{pmatrix} 2 \\ 2 \end{pmatrix} }_{b} \\
\\
B=\{1,4\} \\
\\
\begin{aligned}
\begin{pmatrix} 2 \\ 2 \end{pmatrix}&= \begin{pmatrix} 1 & 0 & 1 & -1\\ 0 & 1 & 1 & 1 \end{pmatrix} x\\
&= x_1\begin{pmatrix} 1 \\ 0 \end{pmatrix}+ \underbrace{x_2}_{=0}\begin{pmatrix} 1 \\ 0 \end{pmatrix}+ \underbrace{x_3}_{=0}\begin{pmatrix} 1 \\ 1 \end{pmatrix}+ x_4\begin{pmatrix} -1 \\ 1 \end{pmatrix} && \text{(set non-basic vars to 0)} \\
&= \begin{pmatrix} 1 & -1\\ 0 & 1 \end{pmatrix} \begin{pmatrix} x_1\\ x_4 \end{pmatrix}
\end{aligned} \\
\\
\begin{aligned}
\begin{pmatrix} x_1\\ x_4 \end{pmatrix}&= \begin{pmatrix} 1 & -1\\ 0 & 1 \end{pmatrix} ^{-1} \begin{pmatrix} 2 \\ 2 \end{pmatrix} \\
&= \begin{pmatrix} 1 & 1\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 2 \\ 2 \end{pmatrix} \\
&= \begin{pmatrix} 4\\ 2 \end{pmatrix}
\end{aligned} \\
\\
\text{basic solution for }B\text{: }x = \begin{pmatrix}
4 & 0 & 0 & 2
\end{pmatrix} ^T
\end{gather*}
$$

Canonical form with different basis
$$
\begin{gather*}
\begin{alignedat}{5} 
& \max \ && z= \underbrace{\begin{pmatrix}
0 & 0 & 2 & 4
\end{pmatrix}}_{c}x \\ &\text{s.t. } \ & \\ &&& \underbrace{ \begin{pmatrix} 1 & 0 & 1 & -1\\ 0 & 1 & 1 & 2 \end{pmatrix} }_{A} x = \underbrace{ \begin{pmatrix} 1\\ 2 \end{pmatrix} }_{b} \\ &&& x_1,x_2,x_3,x_4\geq 0
\end{alignedat} \\
\\
\\
\text{use: }B = \{ 2,3 \} \\
\\
\text{rewriting constraints:} \\
\text{goal: }A_{B} = I \\
\\
\begin{aligned}
\begin{pmatrix} 1 & {\color{red} 0} & {\color{red} 1} & -1\\ 0 & {\color{red} 1} & {\color{red} 1} & 2 \end{pmatrix} x &= \begin{pmatrix} 1\\ 2 \end{pmatrix} \\
\\
\begin{pmatrix} {\color{red} 0} & {\color{red} 1} \\ {\color{red} 1} & {\color{red} 1} \end{pmatrix}^{-1}\begin{pmatrix} 1 & {\color{red} 0} & {\color{red} 1} & -1\\ 0 & {\color{red} 1} & {\color{red} 1} & 2 \end{pmatrix} x &= \begin{pmatrix} {\color{red} 0} & {\color{red} 1} \\ {\color{red} 1} & {\color{red} 1} \end{pmatrix}^{-1}\begin{pmatrix} 1\\ 2 \end{pmatrix} \\
\\
\end{aligned} \\
\boxed{\begin{pmatrix} -1 & {\color{blue} 1} & {\color{blue} 0} & 3\\ 1 & {\color{blue} 0} & {\color{blue} 1} & -1 \end{pmatrix} x = \begin{pmatrix} 1\\ 1 \end{pmatrix}}\\
\\
\text{rewriting objective function:} \\
\text{goal: }\forall j \in B, \ c_{j}= 0
\\
\begin{aligned}
\begin{pmatrix} 1 & 0 & 1 & -1\\ 0 & 1 & 1 & 2 \end{pmatrix} x &= \begin{pmatrix} 1\\ 2 \end{pmatrix} &&\text{(original constraints)} \\
\\
\begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1 & 0 & 1 & -1\\ 0 & 1 & 1 & 2 \end{pmatrix} x &= \begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1\\ 2 \end{pmatrix}
\end{aligned} \\
\\
\begin{aligned}
0 &= - \begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1 & 0 & 1 & -1\\ 0 & 1 & 1 & 2 \end{pmatrix} x + \begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1 \\ 2 \end{pmatrix} \\
z &= \begin{pmatrix}
0 & 0 & 2 & 4
\end{pmatrix}x \\
\\
z &= \underbrace{ \left[ \begin{pmatrix} 0 & {\color{red} 0} & {\color{red} 2} & 4\end{pmatrix} - \begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1 & {\color{red} 0} & {\color{red} 1} & -1\\ 0 & {\color{red} 1} & {\color{red} 1} & 2 \end{pmatrix} \right] }_{ \bar{c}^T } x + \underbrace{ \begin{pmatrix} y_{1} & y_{2}\end{pmatrix} \begin{pmatrix} 1 \\ 2 \end{pmatrix} }_{ \bar{z} }
\end{aligned} \\
\\
\begin{aligned}
\bar{c}^T = \begin{pmatrix} 0 & 0 \end{pmatrix} &= \begin{pmatrix} {\color{red} 0} & {\color{red} 2} \end{pmatrix} - \begin{pmatrix} y_{1} & y_{2} \end{pmatrix} \begin{pmatrix} {\color{red} 0} & {\color{red} 1} \\ {\color{red} 1} & {\color{red} 1} \end{pmatrix} \\
\\
\begin{pmatrix} {\color{red} 0} & {\color{red} 2} \end{pmatrix} &= \begin{pmatrix} y_{1} & y_{2} \end{pmatrix} \begin{pmatrix} {\color{red} 0} & {\color{red} 1} \\ {\color{red} 1} & {\color{red} 1} \end{pmatrix} \\
\\
\begin{pmatrix} \color{red}{0} & \color{red}{1} \\ \color{red}{1} & \color{red}{1} \end{pmatrix} ^{T} \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} &= \begin{pmatrix} \color{red}{0} & \color{red}{1} \\ \color{red}{1} & \color{red}{1} \end{pmatrix} \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \begin{pmatrix} \color{red}{0}\\ \color{red}{2} \end{pmatrix} && \text{(transpose the equation)} \\
\\
\begin{pmatrix} y_1 \\ y_2 \end{pmatrix} &= \begin{pmatrix} \color{red}{0} & \color{red}{1} \\ \color{red}{1} & \color{red}{1} \end{pmatrix}^{-1} \begin{pmatrix} \color{red}{0}\\ \color{red}{2} \end{pmatrix} \\
&=\begin{pmatrix} 2 \\ 0 \end{pmatrix}
\end{aligned} \\
\\
\begin{aligned}
z &= \left[ \begin{pmatrix} 0 & \color{red}{0} & \color{red}{2} & 4 \end{pmatrix} - \begin{pmatrix}2 & 0 \end{pmatrix} \begin{pmatrix} 1 & \color{red}{0} & \color{red}{1} & -1\\ 0 & \color{red}{1} & \color{red}{1} & 2 \end{pmatrix} \right] x + \begin{pmatrix} 1 & 0 \end{pmatrix} \begin{pmatrix} 1 \\ 2 \end{pmatrix} \\
&= [\begin{pmatrix} 0 & 0 & 2 & 4 \end{pmatrix} - \begin{pmatrix}
2 & 0 & -2 & -2
\end{pmatrix}]x + 2
\end{aligned} \\
\\
\boxed{z= \begin{pmatrix}
-2 & {\color{blue} 0} & {\color{blue} 0} & 6
\end{pmatrix}x + 2}
\end{gather*}
$$
> recall that [matrix transpose](/labyrinth/notes/math/ma1522/matrix_transpose) swaps the operands over [matrix multiplication](/labyrinth/notes/math/ma1522/matrix_multiplication)
### Extra
Column sub-matrix notation
$$
\begin{gather*}
\begin{array} {c} \begin{array} {ccccc} \qquad\color{red}{1}& \color{red}{2}\;\; & \color{red}{3}\; & \color{red}{4}\; & \,\,\color{red}{5} \end{array} \\  
A=\begin{pmatrix} \vert & \vert & \vert & \vert & \vert \\ a_{1} & a_{2} & a_{3} & a_{4} & a_{5} \\ \vert  & \vert & \vert & \vert & \vert \end{pmatrix} \end{array} \\
\\
B=\{1,2,3\} \qquad A_{B} = \begin{pmatrix} \vert & \vert & \vert \\ a_{1} & a_{2} & a_{3}  \\ \vert  & \vert & \vert \end{pmatrix} \\
\\
B=\{1,3,4\} \qquad A_{B} = \begin{pmatrix} \vert & \vert & \vert \\ a_{1} & a_{3} & a_{4}  \\ \vert  & \vert & \vert \end{pmatrix}
\end{gather*}
$$

### Extra
Octave function to convert an LP into canonical form
```octave
function [Ac, bc, cc, z0] = canonical_lp(c, A, b, B)
  % Canonical form of:
  %   maximize c' * x
  %   subject to A*x = b, x >= 0
  %
  % B: indices of the basic variables.
  %
  % Output:
  %   Ac*x = bc
  %   z = z0 + cc'*x
  %
  % Ac(:, B) is the identity; cc(B) is zero.

  c = c(:);
  b = b(:);
  B = B(:)';
  [m, n] = size(A);

  if length(c) != n || length(b) != m
    error("Dimensions of c, A, and b do not match.");
  endif

  if length(B) != m || length(unique(B)) != m ...
      || any(B < 1) || any(B > n) || any(B != fix(B))
    error("B must contain m distinct valid column indices.");
  endif

  AB = A(:, B);

  if rank(AB) < m
    error("The selected basis matrix is singular.");
  endif

  Ac = AB \ A;
  bc = AB \ b;

  cB = c(B);
  cc = c - Ac' * cB;
  z0 = cB' * bc;

  % Remove numerical noise in the basis columns.
  Ac(:, B) = eye(m);
  cc(B) = 0;
endfunction
```