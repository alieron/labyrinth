---
tags:
  - co250/chapter6
  - math/optimization
  - to_review
complete: false
prev: /labyrinth/notes/math/co250/subgradients

---
### Summary
KKT theorem
$$
\begin{aligned}
&\text{Suppose} \\
&1) \ g_{1},\dots,g_{k}\text{ are convex} \\
&2) \ \text{there exists a slater point} \\
&3) \ \bar{x}\text{ is feasible} \\
&4) \ I = \{ i: g_{i}(\bar{x}) = 0 \} \\
&5) \ \forall i \in I, \quad \exists \nabla g_{i}(\bar{x}) \\
\\
&\text{then} \\
\\
& \bar{x}\text{ is optimal}\iff -c\in\operatorname{cone}\{s_i:i\in I(\bar x)\}
\end{aligned}
$$

### Concept
#### Karush-Kuhn-Tucker theorem (KKT)
- relax NLP using [supporting halfspaces](/labyrinth/notes/math/co250/subgradients#Supporting_feasible_regions_Halfspace_halfspace), only tight constraints are kept

$$
\begin{gather*}
I = \{ i: g_{i}(\bar{x}) = 0 \} \\
\\
\begin{aligned}
&\begin{array}{rl}
\min && c^T x \\
\text{s.t. } && g_{i}(x)\leq 0 , \ \forall i
\end{array} \\
\\
&\begin{array}{rl}
\max && -c^T x \\
\text{s.t. } && g_{i}(\bar{x})+s_{i}(x-\bar{x}) \leq 0, \ \forall i \in I
\end{array} \\
\\
&\begin{array}{rl}
\max && -c^T x \\
\text{s.t. } && s_{i}x \leq s_{i}\bar{x} - g_{i}(\bar{x}), \ \forall i \in I
\end{array}
\end{aligned}
\end{gather*}
$$

[Cone](/labyrinth/notes/math/co250/geometric_optimality#Cone) of NLP
- applying [geometric optimality](/labyrinth/notes/math/co250/geometric_optimality) to NLP

$$
\bar{x}\text{ is optimal}\iff -c\in\operatorname{cone}\{s_i:i\in I(\bar x)\}
$$





Equivalently, there are multipliers $\lambda_i\ge0$ with stationarity $c+\sum_i\lambda_i\nabla g_i(\bar x)=0$ and complementary slackness $\lambda_i g_i(\bar x)=0$.




#### Slater points
- point that **strictly** satisfies every constraint, no tight constraints

$$
\forall i,\quad g_{i}(\bar{x})< 0
$$
> slater points can be optimal, its possible that the global minimum is somewhere in the middle of the feasible region

TODO:
4 conditions form
investigate slater point condition


$$
\begin{align*}
&g_i(\bar x)\le0 &&\text{(primal feasibility)},\\
&\lambda_i\ge0 &&\text{(dual feasibility)},\\
&\lambda_i g_i(\bar x)=0 &&\text{(complementary slackness)},\\
&\nabla f(\bar x)+\sum_i\lambda_i\nabla g_i(\bar x)=0 &&\text{(stationarity)}.
\end{align*}
$$

### Application
Verify slater point
$$
\begin{array}{rl}
\min && -x_{1}-x_{2} \\
\text{s.t. } && -x_{2}+x_{1}^{2} \leq 0 \\
&& -x_{1}+x_{2}^{2} \leq 0 \\
&& -x_{1}+\frac{1}{2} \leq 0
\end{array} \\
\\
\hat{x} = \begin{pmatrix}
\frac{3}{4} \\
\frac{3}{4}
\end{pmatrix} \\
\\
\\
\begin{array}{c|c|c}
\text{constraint} & \text{at }\hat{x} & \text{status} \\
\hline
-x_{2}+x_{1}^{2} \leq 0 & -\frac{3}{16} <0 & \text{not tight} \\
-x_{1}+x_{2}^{2} \leq 0 & -\frac{3}{16}<0 & \text{not tight} \\
-x_{1}+\frac{1}{2} \leq 0 & -\frac{1}{4}< 0 & \text{not tight}
\end{array}
$$
```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc}
\begin{document}
\begin{tikzpicture}[scale=3,>=Stealth]
\fill[teal,fill opacity=0.12] (.5,.25)--plot[domain=.5:1,samples=50] (\x,{\x*\x})--plot[domain=1:.5,samples=50] (\x,{sqrt(\x)})--cycle;
\draw[->] (0,0)--(1.45,0) node[right] {$x_1$};\draw[->] (0,0)--(0,1.45) node[above] {$x_2$};
\draw[teal,domain=0:1.15,samples=60] plot (\x,{\x*\x});
\draw[teal,domain=0:1.3,samples=60] plot (\x,{sqrt(\x)});
\draw[dashed] (.5,0)--(.5,1.3);
\draw[orange,domain=.45:1.2] plot(\x,{2*\x-1});
\draw[orange,domain=.1:1.3] plot(\x,{(1+\x)/2});
\fill (0.75,0.75) circle(.7pt) node[above=0.5] {$(\frac{3}{4},\frac{3}{4})$};
\end{tikzpicture}
\end{document}
```

Verifying optimality of NLP
- similar to [verifying optimality in a regular LP](/labyrinth/notes/math/co250/geometric_optimality#^239883)

$$
\begin{array}{rl}
\min && -x_{1}-x_{2} \\
\text{s.t. } && -x_{2}+x_{1}^{2} \leq 0 \\
&& -x_{1}+x_{2}^{2} \leq 0 \\
&& -x_{1}+\frac{1}{2} \leq 0
\end{array} \\
\\
\bar{x} = \begin{pmatrix}
1 \\
1
\end{pmatrix} \\
\\
\begin{array}{c|c|c}
\text{constraint} & \text{at }\bar{x} & \text{status} \\
\hline
-x_{2}+x_{1}^{2} \leq 0 & 0=0& \text{tight} \\
-x_{1}+x_{2}^{2} \leq 0 & 0=0 & \text{tight} \\
-x_{1}+\frac{1}{2} \leq 0 & -\frac{1}{2}< 0 & \text{not tight}
\end{array} \\
\\
s_{1} = \nabla g_{1}(x) = \begin{pmatrix}
2 \\
-1
\end{pmatrix}, \quad s_{2} = \nabla g_{2}(x) = \begin{pmatrix}
-1 \\
2
\end{pmatrix} \\
\\

$$
```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc}
\begin{document}
\begin{tikzpicture}[scale=3,>=Stealth]
\fill[teal,fill opacity=0.12] (.5,.25)--plot[domain=.5:1,samples=50] (\x,{\x*\x})--plot[domain=1:.5,samples=50] (\x,{sqrt(\x)})--cycle;
\draw[->] (0,0)--(1.45,0) node[right] {$x_1$};\draw[->] (0,0)--(0,1.45) node[above] {$x_2$};
\draw[teal,domain=0:1.15,samples=60] plot (\x,{\x*\x});
\draw[teal,domain=0:1.3,samples=60] plot (\x,{sqrt(\x)});
\draw[dashed] (.5,0)--(.5,1.3);
\draw[orange,domain=.45:1.2] plot(\x,{2*\x-1});
\draw[orange,domain=.1:1.3] plot(\x,{(1+\x)/2});
\fill (1,1) circle(.7pt) node[above left] {$(1,1)$};
\draw[->,thick] (1,1)--(1.33,1.33) node[right] {$-c$};
\end{tikzpicture}
\end{document}
```