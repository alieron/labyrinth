---
tags:
  - co250/chapter5
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/geometric_optimality
next: /labyrinth/notes/math/co250/cutting_planes

---
### Summary
LP relaxation outcome to IP outcome

| LP relaxation outcome                 | IP outcome                                  |
| ------------------------------------- | ------------------------------------------- |
| $\bar{x}$ is optimal and is integer   | $\bar{x}$ is optimal                        |
| infeasible                            | infeasible                                  |
| $\bar{x}$ is optimal but not integral | infeasible or there is some integer optimal |
| unbounded                             | infeasible or unbounded                     |

### Concept
#### LP relaxation
- relaxing an [IP](/labyrinth/notes/math/co250/integer_programs) into a [LP](/labyrinth/notes/math/co250/linear_programs)
- removing integrality increases the [feasible region](/labyrinth/notes/math/co250/feasible_regions)

$$
\max\{c^Tx:Ax\le b,\ x\in \mathbb{Z}^n\}\longrightarrow \max\{c^Tx:Ax\le b,\ x\in \mathbb{R}^n\} \\
\\
z_{IP} \leq z_{LP}
$$
> either the integer solution is the best or there is a better fractional optimum

#### Convex hull
- unique smallest convex set containing a set of values

$$
S \subseteq \mathbb{R}^n \\
\\
\operatorname{conv}(S)
=
\left\{\sum_{i=1}^{k}\lambda_i v_i:
v_i\in S,\ \lambda_i\ge0,\ \sum_{i=1}^{k}\lambda_i=1\right\}
$$
> taking the line between extreme points idea from [convexity](/labyrinth/notes/math/co250/convexity#Convexity), with the input set as the extreme points 

Integer hull
- conceptual idea, not practical

$$
P_I=\operatorname{conv}(P\cap\mathbb Z^n)
$$

#### Meyer's theorem
$$
A\in \mathbb{Q}^{m\times n}\land b \in \mathbb{Q}^m \implies \operatorname{conv}\{ x \in \mathbb{Z}^n: Ax\leq b \}\text{ is a polyhedron}
$$

LP relaxation is solving in the integer hull
- IP is LP over the integer hull

$$
\underbrace{\max\{c^Tx:x\in S\}}_{\text{IP}}
\quad\longrightarrow\quad
\underbrace{\max\{c^Tx:x\in\operatorname{conv}(S)\}}_{\text{LP over the integer hull}}
$$


### Application
Rounding fails
$$
\begin{array}{rl}
\max && x_{1}+x_{2} \\
\text{s.t. } && 2x_{1}+2x_{2}\leq 3 \\
&& x\geq 0 \\
&& {\color{red} x \in \mathbb{Z}^2 }
\end{array} \\
\\
\bar{x}_{LP} = \begin{pmatrix}
\frac{3}{4} \\
\frac{3}{4}
\end{pmatrix} \\
\\
\text{round down: }\begin{pmatrix}
0 \\
0
\end{pmatrix} \\
\\
\text{but there is a better feasible solution: }\begin{pmatrix}
1 \\
0
\end{pmatrix}
$$

Convex hull
$$
P=\left\{x\ge0:x_1+x_2\le\frac52\right\} \\
\\
\begin{aligned}
S&=\{(0,0),(1,0),(2,0),(0,1),(1,1),(0,2)\},\\
P_I&=\operatorname{conv}(S)
=\{x\ge0:x_1+x_2\le2\}
\end{aligned}
$$
```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}

\begin{document}
\begin{tikzpicture}[>=Stealth,scale=1.7]

% Original LP feasible region P
\fill[orange,fill opacity=0.15]
  (0,0)--(2.5,0)--(0,2.5)--cycle;

% Convex hull of the integer points
\fill[cyan,fill opacity=0.22]
  (0,0)--(2,0)--(0,2)--cycle;

% Axes
\draw[->,gray] (-0.25,0)--(3,0) node[right] {$x_1$};
\draw[->,gray] (0,-0.25)--(0,3) node[above] {$x_2$};

% Grid
\foreach \i in {1,2}{
  \draw[gray,dotted] (\i,0)--(\i,2.6);
  \draw[gray,dotted] (0,\i)--(2.6,\i);
  \node[below,gray] at (\i,0) {$\i$};
  \node[left,gray] at (0,\i) {$\i$};
}
\node[below left,gray] at (0,0) {$0$};

% Boundaries
\draw[orange,thick]
  (0,0)--(2.5,0)--(0,2.5)--cycle;

\draw[cyan,very thick]
  (0,0)--(2,0)--(0,2)--cycle;

% Integer feasible points
\foreach \x/\y in {0/0,1/0,2/0,0/1,1/1,0/2}{
  \fill[cyan] (\x,\y) circle[radius=1.8pt];
}

% Example fractional point still inside the hull
\draw[cyan] (0.5,0.5) circle[radius=1.8pt];
\node[cyan,right,font=\small] at (0.55,0.5)
  {$(\frac12,\frac12)$};

% Boundary labels
\node[orange,above right,font=\small] at (1.4,1.1)
  {$x_1+x_2=\frac52$};

\node[cyan,below left,font=\small] at (1.1,0.9)
  {$x_1+x_2=2$};

% Legend
\node[orange,anchor=west] at (0,-0.55)
  {$P$: original LP region};
\node[cyan,anchor=west] at (0,-0.9)
  {$P_I$: hull of integer points};

\end{tikzpicture}
\end{document}
```

