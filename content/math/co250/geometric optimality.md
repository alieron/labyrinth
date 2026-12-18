---
tags:
  - co250/chapter4
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/complementary_slackness
next: /labyrinth/notes/math/co250/convex_hulls

---
### Concept
#### Cone
- similar to a [linear combination](/labyrinth/notes/math/ma1522/linear_combinations) but only in the +ve direction

$$
\operatorname{cone}(v^1,\ldots,v^k)=\left\{\sum_i\lambda_i v^i:\lambda_i\ge0\right\}
$$

#### Geometric optimality
- optimal iff the objective is in the cone of the tight constraints

$$
\max\{c^Tx:Ax\le b,\ x\text{ free}\}\longrightarrow \min\{b^Ty:A^Ty = c,\ y\ge0\} \\
\\
\bar x\text{ is optimal}\iff c\in\operatorname{cone}\{a_i:i\text{ tight at }\bar x\}
$$

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc}

\begin{document}
\begin{tikzpicture}[>=Stealth,scale=.9]
  \fill[cyan,fill opacity=0.12]
	  (0,0) rectangle (3,2);
  \draw[black] (0,0) rectangle (3,2);

	\fill[orange,fill opacity=0.12]
	  (3,2) rectangle (5,4);

  \fill (3,2) circle[radius=2pt]
    node[below left] {$\bar x$};

  \draw[->,very thick,cyan]
    (3,2)--(4.8,2) node[below] {$a_1$};

  \draw[->,very thick,cyan]
    (3,2)--(3,3.8) node[left] {$a_2$};

  \draw[->,thick,orange]
    (3,2)--(4.4,3.2)
    node[right] {$c=\lambda_1a_1+\lambda_2a_2$};

  \node at (1.4,1) {feasible};
\end{tikzpicture}
\end{document}
```

$$
\begin{align*}
&\text{Claim: }\bar x\text{ is optimal}\iff c\in\operatorname{cone}\{a_i:i\text{ tight at }\bar x\} \\
\\
&\text{Let }I:=\{i:a_i^T\bar x=b_i\} \\
\\
&(\impliedby) \ \text{Suppose }c = \sum_{i\in I} \lambda_{i} a_{i}, \ \lambda \geq 0 \\
&\quad\text{then for every feasible }x\\
&\quad\begin{aligned}[t]
c^T(x-\bar{x}) &= \sum_{i=I} \lambda_{i} (a_{i}^T x_{i} - a_{i}^T \bar{x}_{i}) \\
&= \sum_{i=I} \lambda_{i} (a_{i}^T x_{i} - b_{i}) \\
&\leq 0 && \text{(}a_{i}^T x_{i}\leq b_{i}\text{ since }Ax \leq b\text{)}
\end{aligned} \\
\\
&\quad\therefore c^Tx\leq c^T\bar{x} \implies \bar{x}\text{ is optimal} \\
\\
&(\implies) \ \text{Suppose }\bar{x}\text{ is optimal} \\
&\quad\text{then by strong duality }c^T\bar{x} = b^T\bar{y}, \ A^Ty = c,\ y\geq 0\\
\\
&\quad\begin{aligned}
0 &=b^T\bar y-c^T\bar x\\
&=\bar y^T(b-A\bar x)\\
&=\sum_{i=1}^m\bar y_i(b_i-a_i^T\bar x)
\end{aligned} \\
\\
&\quad \forall i, \quad \bar y_i(b_i-a_i^T\bar x) = 0 \\
& \quad \forall i\not\in I, \quad b_{i}-a_{i}^T\bar{x} > 0 \implies \bar{y}_{i} = 0 \\
\\
&\quad c = A^T\bar{y} = \sum_{i= I}^{m} \bar{y}_{i}a_{i} = \sum_{i\in I} \bar{y}_{i}a_{i} \\
\\
&\quad \therefore c \in \operatorname{cone}\{a_i:i\text{ tight at }\bar x\} \\
\\
&\therefore \bar x\text{ is optimal}\iff c\in\operatorname{cone}\{a_i:i\text{ tight at }\bar x\} \\
&&\square
\end{align*}
$$
> this is essentially saying that to verify optimality, we only need to check the tight constraints

### Application
Verifying optimality ^239883
$$
\begin{array}{rl}
\max && 3x_{1}+2x_{2} \\
\text{s.t. } && x_{1}\leq 2 \\
&& x_{2}\leq 3 \\
&& x_{1}+x_{2} \leq 10 \\
&& x \geq 0
\end{array} \\
\\
\bar{x} = \begin{pmatrix}
2 \\
3
\end{pmatrix} \\
\\
\begin{array}{c|c|c}
\text{constraint} & \text{at }\bar{x} & \text{status} \\
\hline
x_{1} \leq 2 & 2 = 2 & \text{tight} \\
x_{2}\leq 3 & 3=3 & \text{tight} \\
x_{1}+x_{2} \leq 10 & 5< 10 & \text{not tight}
\end{array} \\
\\
c = \begin{pmatrix}
3 \\
2
\end{pmatrix} \in \operatorname{cone}\left\{ \begin{pmatrix}
1 \\
0
\end{pmatrix}, \begin{pmatrix}
0 \\
1
\end{pmatrix} \right\} \\
\\
\therefore \bar{x}\text{ is optimal}
$$


