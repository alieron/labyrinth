---
tags:
  - co250/chapter5
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/convex_hulls
next: /labyrinth/notes/math/co250/convex_nonlinear_programs

---
### Concept
#### Cutting plane
- aka Gomory cut
- works on LPs in [canonical form](/labyrinth/notes/math/co250/canonical_form), therefore perform them only post [simplex](/labyrinth/notes/math/co250/simplex_algorithm)
- preserves every integer feasible point, excludes fractional optimum

$$
\begin{align*}
\text{Canonical row:} &&& x_{B(i)} + \sum_{j\in N} \bar{a}_{ij}x_{j} = \bar{b}_{i}, \ \bar{b}_{i}\text{ is fractional} \\
\\
&&& x_{B(i)} + \sum_{j\in N} \lfloor \bar{a}_{ij} \rfloor x_{j} \leq \lfloor \bar{b}_{i} \rfloor \\
\\
\text{Cut:} &&& \sum_{j\in N} (\bar{a}_{ij}-\lfloor \bar{a}_{ij} \rfloor)x_{j} = \bar{b}_{i} - \lfloor \bar{b}_{i} \rfloor
\end{align*}
$$


```
repeat
  solve the current LP relaxation
  if infeasible:
	  report IP infeasible
  if an optimal solution is integral:
	  return it

  derive a valid cut violated by that solution
  add it to the LP
```


### Application
Cutting plane
$$
\begin{array}{rl}
\max && 2x_{1}+5x_{2} \\
\text{s.t. } && x_{1}+4x_{2}\leq 8 \\
&& x_{1}+x_{2}\leq 4 \\
&& x \geq 0, x \in \mathbb{Z}^n
\end{array} \\
\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
1 & 0 & -\frac{1}{3} & \frac{4}{3} & 0 & \frac{8}{3}\\
0 & 1 & \frac{1}{3} & -\frac{1}{3} & 0 & \frac{4}{3}\\ \hline
0 & 0 & 1 & 1 & 1 & 12
\end{array} \\
\\
\\
\text{cut using row 1:} \\
\\
x_{1} + \left\lfloor  -\frac{1}{3}  \right\rfloor x_{3} + \left\lfloor  \frac{4}{3}  \right\rfloor x_{4} \leq 2  \\
x_{1}-x_{3}+x_{4} \leq 2 \\
\\
x_{3} = 8 - x_{1}-4x_{2} \\
x_{4}= 4 - x_{1}-x_{2} \\
\\
x_{1} -(8 - x_{1}-4x_{2}) + (4 - x_{1}-x_{2}) = x_{1} + 3x_{2} -4 \leq 2 \\
x_{1} + 3x_{2} \leq 6 \\
\\
\begin{array}{cccccc|c}
x_1 & x_2 & x_3 & x_4 & x_{5} & z & \text{RHS}\\ \hline
1 & 0 & 0 & \frac{3}{2} & -\frac{1}{2} & 0 & 3\\
0 & 1 & 0 & -\frac{1}{2} & \frac{1}{2} & 0 & 1 \\
0 & 0 & 1 & \frac{1}{2} & -\frac{3}{2} & 0 & 1\\ \hline
0 & 0 & 0 & \frac{1}{2} & \frac{3}{2} & 1 & 11
\end{array} \\
\\
\bar{x}_{IP} = \begin{pmatrix}
3 \\
1
\end{pmatrix}
$$

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc}
\begin{document}
\begin{tikzpicture}[scale=.85,>=Stealth]
\fill[cyan,fill opacity=0.12] (0,0)--(4,0)--(2.667,1.333)--(0,2)--cycle;
\draw[cyan] (0,0)--(4,0)--(2.667,1.333)--(0,2)--cycle;
\draw[->] (0,0)--(4.8,0) node[right] {$x_1$};\draw[->] (0,0)--(0,2.9) node[above] {$x_2$};
\foreach \x in {0,...,4}{\foreach \y in {0,...,2}{\fill[gray] (\x,\y) circle(1.4pt);}}
\draw[thick,orange] (0,2)--(4.5,.5) node[right] {$x_1+3x_2=6$};
\fill[orange] (2.667,1.333) circle(2.5pt) node[above right] {fractional optimum};
\fill[teal] (3,1) circle(2.7pt) node[below left] {integer optimum};
\end{tikzpicture}
\end{document}
```
