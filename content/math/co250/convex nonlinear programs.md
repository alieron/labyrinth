---
tags:
  - co250/chapter6
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/cutting_planes
pred: "[nonlinear programs](/labyrinth/notes/math/co250/nonlinear_programs)"
next: /labyrinth/notes/math/co250/convex_functions

---
### Concept
#### Local minimum
- minimizes the objective over all feasible points within a small distance

$$
\min\{ f(x):x \in S \} \\
\\
\exists\delta >0, \quad \forall x \in S, \quad f(\bar{x})\leq f(x)\land \left\lVert x-\bar{x} \right\rVert \leq \delta \implies \bar{x}\text{ is a local minimum}
$$

#### Global minimum
- minimizes the objective over all feasible points

$$
\forall x \in S, \quad f(x^*) \leq f(x) \implies x^*\text{ is the global minimum}
$$

#### NLP with linear objective
$$
\min\{ c^Tx: x \in S \} \\
\\
S\text{ is convex} \land \bar{x}\text{ is a local minimum} \implies \bar{x}\text{ is the global minimum}
$$

$$
\begin{align*}
&\text{Claim: }S\text{ is convex} \land \bar{x}\text{ is a local minimum} \implies \bar{x}\text{ is the global minimum} \\
\\
&\text{Suppose not, }\exists x^* \in S\text{ with }c^Tx^* < c^T\bar{x} \\
\\
&\text{Let }x(\lambda) = \lambda x^*+(1-\lambda)\bar{x}, \ \lambda \in (0,1) \\
\\
&\quad S\text{ is convex} \implies x(\lambda) \in S \\
\\
&\quad \begin{aligned}
\left\lVert x(\lambda) - \bar{x} \right\rVert &= \left\lVert \lambda x^*+(1-\lambda)\bar{x} - \bar{x} \right\rVert \\
&= \left\lVert \lambda x^* - \lambda \bar{x} \right\rVert \\
&= \lambda \left\lVert x^* - \bar{x} \right\rVert \\
&< \lambda \delta && \text{(}\lambda\text{ sufficiently small)} \\
&< \delta
\end{aligned} \\
\\
&\quad \begin{aligned}
c^Tx(t)
&=(1-t)c^T\bar x+t c^Tx^*\\
&<(1-t)c^T\bar x+t c^T\bar x\\
&=c^T\bar x.
\end{aligned} \\
\\
&\text{Contradiction, }x(\lambda)\text{ violates }\bar{x}\text{ local minimality} \\
\\
&\therefore S\text{ is convex} \land \bar{x}\text{ is a local minimum} \implies \bar{x}\text{ is the global minimum} \\
&&\square
\end{align*}
$$




