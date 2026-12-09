---
tags:
  - "#cs341/chapter6"
complete: false
prev: /labyrinth/notes/cs/cs341/polynomial-time_reductions
next: /labyrinth/notes/cs/cs341/P_&_NP

---
### Concept
 reduces to max independent set

#### Example: one gadget per clause

$$
\phi=\underbrace{(x\lor y\lor\neg z)}_{C_1}\land
\underbrace{(x\lor\neg y\lor z)}_{C_2}\land
\underbrace{(\neg x)}_{C_3}\land
\underbrace{(y\lor z)}_{C_4}.
$$

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node at (-3,4) {$C_1$}; \node at (3,4) {$C_2$};
\node at (-3,-2.3) {$C_3$}; \node at (3,-2.3) {$C_4$};
\node[vertex] (ax) at (-4,3) {$x$};
\node[vertex] (ay) at (-2,3) {$y$};
\node[vertex] (an) at (-3,1.5) {$\neg z$};
\node[vertex] (bx) at (2,3) {$x$};
\node[vertex] (bn) at (4,3) {$\neg y$};
\node[vertex] (bz) at (3,1.5) {$z$};
\node[vertex] (cn) at (-3,-1.5) {$\neg x$};
\node[vertex] (dy) at (2,-1.5) {$y$};
\node[vertex] (dz) at (4,-1.5) {$z$};
\draw (ax)--(ay)--(an)--(ax);
\draw (bx)--(bn)--(bz)--(bx);
\draw (dy)--(dz);
\end{tikzpicture}
\end{document}
```

Make one vertex for **each occurrence** of a literal, then join every pair within each clause. An independent set can choose **at most one vertex per clause**: a triangle for $C_1,C_2$, a singleton for $C_3$, and an edge for $C_4$. There are four clauses, so set the target to $k=4$. Your formula has clauses of *at most* three literals; if 3SAT requires exactly three, repeating literals pads the shorter clauses without changing satisfiability, but is unnecessary for this construction.

#### Add edges between contradictory choices

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node at (-3,4) {$C_1$}; \node at (3,4) {$C_2$};
\node at (-3,-2.3) {$C_3$}; \node at (3,-2.3) {$C_4$};
\node[vertex] (ax) at (-4,3) {$x$};
\node[vertex] (ay) at (-2,3) {$y$};
\node[vertex] (an) at (-3,1.5) {$\neg z$};
\node[vertex] (bx) at (2,3) {$x$};
\node[vertex] (bn) at (4,3) {$\neg y$};
\node[vertex] (bz) at (3,1.5) {$z$};
\node[vertex] (cn) at (-3,-1.5) {$\neg x$};
\node[vertex] (dy) at (2,-1.5) {$y$};
\node[vertex] (dz) at (4,-1.5) {$z$};
\draw (ax)--(ay)--(an)--(ax);
\draw (bx)--(bn)--(bz)--(bx);
\draw (dy)--(dz);
\draw[red,dashed] (ax) to[bend right=25] (cn);
\draw[red,dashed] (bx)--(cn);
\draw[red,dashed] (ay) to[bend left=25] (bn);
\draw[red,dashed] (dy) to[bend right=25] (bn);
\draw[red,dashed] (an)--(bz);
\draw[red,dashed] (an)--(dz);
\end{tikzpicture}
\end{document}
```

Black edges forbid choosing two literals from the same clause. Red dashed edges join **every complementary pair across clauses**: $x$ with $\neg x$, $y$ with $\neg y$, and $z$ with $\neg z$. For example, selecting $x$ from $C_1$ and $\neg x$ from $C_3$ would demand both $x=\mathrm{true}$ and $x=\mathrm{false}$, so that pair must be forbidden. Equal literals in different clauses are **not** joined just because they are equal. Edge crossings without a circle are not vertices.

#### Read an independent set as a satisfying assignment

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\tikzstyle{chosen}=[vertex,draw=green!60!black,very thick,fill=cyan!20]
\begin{document}
\begin{tikzpicture}[thick]
\node at (-3,4) {$C_1$}; \node at (3,4) {$C_2$};
\node at (-3,-2.3) {$C_3$}; \node at (3,-2.3) {$C_4$};
\node[vertex] (ax) at (-4,3) {$x$};
\node[chosen] (ay) at (-2,3) {$y$};
\node[vertex] (an) at (-3,1.5) {$\neg z$};
\node[vertex] (bx) at (2,3) {$x$};
\node[vertex] (bn) at (4,3) {$\neg y$};
\node[chosen] (bz) at (3,1.5) {$z$};
\node[chosen] (cn) at (-3,-1.5) {$\neg x$};
\node[chosen] (dy) at (2,-1.5) {$y$};
\node[vertex] (dz) at (4,-1.5) {$z$};
\draw[gray] (ax)--(ay)--(an)--(ax);
\draw[gray] (bx)--(bn)--(bz)--(bx);
\draw[gray] (dy)--(dz);
\draw[red,dashed] (ax) to[bend right=25] (cn);
\draw[red,dashed] (bx)--(cn);
\draw[red,dashed] (ay) to[bend left=25] (bn);
\draw[red,dashed] (dy) to[bend right=25] (bn);
\draw[red,dashed] (an)--(bz);
\draw[red,dashed] (an)--(dz);
\end{tikzpicture}
\end{document}
```

The four cyan-filled, green-outlined vertices choose $y$ from $C_1$, $z$ from $C_2$, $\neg x$ from $C_3$, and $y$ from $C_4$. None are adjacent, so they form an independent set of size $4$, giving the satisfying assignment $x=\mathrm{false},\ y=\mathrm{true},\ z=\mathrm{true}$. Choosing two occurrences of $y$ is allowed: they agree on the assignment and belong to different clauses.

**Why the reduction works:** a satisfying assignment lets us choose one true literal per clause, with no contradictory pair. Conversely, an independent set of size $4$ must choose exactly one literal from each clause; no complementary pair can be chosen, so we can make all chosen literals true simultaneously (and assign any unchosen variables arbitrarily). Hence $\phi$ is satisfiable **if and only if** this graph has an independent set of size at least $4$. Since each clause contributes at most one vertex, this example's maximum independent set has size exactly $4$.
