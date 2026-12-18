---
tags:
  - co250/chapter6
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/convex_nonlinear_programs
next: /labyrinth/notes/math/co250/subgradients

---
### Concept
#### Convex functions
- extension of the [convexity](/labyrinth/notes/math/co250/convexity) definition to functions
- using the line between two points

$$
f: \mathbb{R}^n \to \mathbb{R} \\
\\
f(\lambda a+(1-\lambda)b)\le\lambda f(a)+(1-\lambda)f(b),\qquad \lambda\in[0,1]
$$

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc}
\begin{document}
\begin{tikzpicture}[>=Stealth,scale=.85]
\draw[->] (-2.3,0)--(2.6,0) node[right] {$x$};\draw[->] (0,-.2)--(0,4.5) node[above] {$f$};
\draw[thick,teal,domain=-2:2,samples=80] plot (\x,{\x*\x});
\draw[thick,orange] (-1.5,2.25)--(1.8,3.24);
\draw[dashed] (.4,.16)--(.4,2.82);
\node[right] at (.4,1.5) {graph below chord};
\end{tikzpicture}
\end{document}
```


#### Sublevel
- convex set induced by a convex function

$$
g\text{ is convex} \implies S = \{x:g(x)\le\beta\}\text{ is convex}
$$

$$
\begin{align*}
&\text{Claim: }g\text{ is convex} \implies S = \{x:g(x)\le\beta\}\text{ is convex} \\
\\
&\text{Suppose }a,b\in S \\
\\
&\text{Let }x = \lambda a + (1-\lambda)b \\
\\
&\quad\begin{aligned}
g(x) &= g(\lambda a+(1-\lambda)b) \\
&\leq \underbrace{ \lambda }_{ \geq 0 } \underbrace{ g(a) }_{ \leq\beta } + \underbrace{ (1-\lambda) }_{ \geq 0 }\underbrace{ g(b) }_{ \leq\beta } \\
&\leq \lambda\beta + (1-\lambda)\beta \\
&= \beta
\end{aligned} \\
\\
&\quad\therefore x \in S \\
\\
&\therefore g\text{ is convex} \implies S = \{x:g(x)\le\beta\}\text{ is convex}
\end{align*}
$$

Intersection of sublevels
- using the [intersection of convex sets](/labyrinth/notes/math/co250/convexity#^1f910c)

TODO

#### Epigraph
- set of points above the function

$$
\operatorname{epi}(f)=\left\{\begin{pmatrix}t \\ x \end{pmatrix}:t\ge f(x)\right\}\subseteq\mathbb R^{n+1}
$$

Convexity of epigraph
TODO
$$
\begin{align*}
&\text{Claim: }f\text{ is convex} \iff \operatorname{epi}(f)\text{ is convex} \\
\\
&(\implies) \ \text{Suppose }f\text{ is convex} \\
\\
\\
&(\impliedby) \ 
\end{align*}
$$
![[temp3.png]]

### Application
Function is convex
$$
f(x) = x^{2} \\
\\
\begin{aligned}
(\lambda a+(1-\lambda)b)^{2} &\overset{?}{\leq} \lambda a^{2} + (1-\lambda)b^{2} \\
\lambda^{2} a^{2} + 2\lambda(1-\lambda)ab +(1-\lambda)^{2}b^{2} &\overset{?}{\leq} \lambda a^{2} + (1-\lambda)b^{2} \\
2\lambda(1-\lambda)ab &\overset{?}{\leq} (\lambda - \lambda^{2}) a^{2}+ ((1-\lambda) - (1-\lambda)^{2})b^{2} \\
2\lambda(1-\lambda)ab &\overset{?}{\leq} (\lambda - \lambda^{2}) a^{2}+ (\lambda-\lambda^{2})b^{2} \\
2\lambda(1-\lambda)ab &\overset{?}{\leq} \lambda (1- \lambda) (a^{2}+ b^{2}) \\
2ab &\overset{?}{\leq} a^{2}+ b^{2} && \lambda, (1- \lambda)\geq 0 \\
a^{2}+ b^{2} - 2ab &\overset{?}{\geq} 0 \\
a^{2}+ b^{2} - 2ab &= (a-b)^{2} {\geq} 0 
\end{aligned}
$$

Max of convex functions is convex
$$
\forall i = i,\dots, k, \quad g_{i}(\lambda a+(1-\lambda)b) \leq \lambda g_{i}(a) + (1-\lambda)g_{i}(b) \\
\\
g = \max_{1\leq i \leq k}\{ g_{i} \} \\
\\
\forall i, \ g_{i} \leq g \\
\\
\begin{aligned}
g_{i}(\lambda a+(1-\lambda)b) &\leq \lambda g_{i}(a) + (1-\lambda)g_{i}(b) \\
&\leq \lambda g(a) + (1-\lambda)g(b) \\
\\
g(\lambda a+(1-\lambda)b) &= \max_{1\leq i \leq k} (g_{i}(\lambda a + (1-\lambda)b)) \\
&\leq \lambda g(a) + (1-\lambda)g(b)
\end{aligned} \\
\\
\therefore g\text{ is convex}
$$