---
tags:
  - co250/chapter2
  - math/optimization
  - math/geometry
  - math/higher_dimensions
complete: false
prev: /labyrinth/notes/math/co250/two-phase_simplex
next: /labyrinth/notes/math/co250/convexity

---
### Summary
Extreme points
$$
\bar x\text{ is extreme}\iff\operatorname{rank}(\bar A)=n
$$

### Concept
#### Hyperplane
- set of solutions to a linear equation

$$
\{\begin{array}{c|c} x & a^Tx = \beta \end{array}\}
$$

Dimension of hyperplanes
- the hyperplane passing through 0 is a [vector space](/labyrinth/notes/math/math235/vector_spaces)

$$
\begin{gather*}
H_{0} = \{\begin{array}{c|c} x & a^T x = 0 \end{array}\} \\
\\
\operatorname{dim}(H_{0}) = n - \operatorname{rank}(a) = n-1
\end{gather*}
$$
> one linear constraint removes one degree of freedom

#### Halfspace
- set of solutions to a linear inequality

$$
\{\begin{array}{c|c} x & a^Tx \leq \beta \end{array}\}
$$
> a polyhedron is the intersection of a finite set of halfspaces



![[Pasted image 20261020221306.png]]

#### Translate
$$
\begin{gather*}
S, S' \subseteq \mathbb{R}^n \\
\\
\exists p \in \mathbb{R}^n, \ S' = \{\begin{array}{c|c} s + p & s \in S \end{array}\} \implies S'\text{ is a translate of }S
\end{gather*}
$$

![[translate_hyperplane.png|600]]
> translate all the elements of a set

Translate of [hyperplanes](/labyrinth/notes/math/co250/feasible_regions#Hyperplane)
$$
\begin{gather*}
\begin{aligned}
H &= \{\begin{array}{c|c} x & a^Tx = \beta \end{array}\} \\
H_{0} &= \{\begin{array}{c|c} x & a^Tx = 0 \end{array}\}
\end{aligned} \\
\\
H\text{ is a translate of }H_{0} \\
\\
\begin{aligned}
&\text{Claim: }x \in H_{0} \iff x+p \in H \\
\\
&\text{Suppose }x \in H_{0}, p \in H  \\
\\
&\text{then }\begin{aligned}[t]
x \in H_{0} &\iff a^Tx = 0\\
&\iff a^T x + a^Tp = 0 + a^T p \\
&\iff a^T (x+p) = \beta \\
&\iff x+p \in H
\end{aligned}
\end{aligned} \\
&\square
\end{gather*}
$$

Translate of [halfspaces](/labyrinth/notes/math/co250/feasible_regions#Halfspace)
TODO
similar to above

#### Polyhedra
- technically polytropes, for generalizing to $n$ dimensions
- region bounded by constraints/intersection of [halfspaces](/labyrinth/notes/math/co250/feasible_regions#Halfspace)

$$
P \subseteq \mathbb{R}^n\text{ is a polyhedron if } P = \{\begin{array}{c|c} x & Ax \leq b \end{array}\}
$$
> polyhedra cannot have "dents" or "holes", the idea of [convexity](/labyrinth/notes/math/co250/convexity)

Feasible region of LP is a polyhedron
TODO
### Application
[SEF](/labyrinth/notes/math/co250/standard_equality_form) to polyhedron form
- turn equalities into >= and <=

$$
\begin{gather*}
\begin{array}{ll}
\max & \begin{pmatrix}
1 & 3 & 2
\end{pmatrix}x\\
\text{s.t.} \\
& \begin{pmatrix}
1 & 2 & -1 \\
3 & 4 & 5
\end{pmatrix}x = \begin{pmatrix}
2 \\
12
\end{pmatrix} \\
& x \geq 0
\end{array}\\
\\
\\
\begin{pmatrix}
1 & 2 & -1 \\
-1 & -2 & 1 \\
3 & 4 & 5 \\
-3 & -4 & -5 \\
-1 & 0 & 0 \\
0 & -1 & 0 \\
0 & 0 & -1
\end{pmatrix}x \leq \begin{pmatrix}
2 \\
-2 \\
12 \\
-12 \\
0 \\
0 \\
0
\end{pmatrix}
\end{gather*}
$$
