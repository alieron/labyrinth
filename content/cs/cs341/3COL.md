---
tags:
  - cs341/chapter6
complete: false
prev: /labyrinth/notes/cs/cs341/hamiltonian_cycle
next: /labyrinth/notes/cs/cs341/3DM

---
### Concept

A proper **3-colouring** assigns at most three colours to vertices so that the endpoints of every edge have different colours. To reduce [3SAT](/labyrinth/notes/cs/cs341/3SAT) to 3COL, build an undirected graph whose colourings encode exactly the satisfying assignments.

#### Palette and variable gadgets

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\tikzstyle{true}=[vertex,color=green]
\tikzstyle{false}=[vertex,color=red]
\tikzstyle{base}=[vertex,color=blue]
\begin{document}
\begin{tikzpicture}[thick]
\node[true] (t) at (-1,2) {$T$};
\node[false] (f) at (1,2) {$F$};
\node[base] (b) at (0,.5) {$B$};
\draw (t)--(f)--(b)--(t);
\node[false] (x) at (-3,-1.5) {$x$};
\node[true] (nx) at (-1.8,-1.5) {$\neg x$};
\node[true] (y) at (-.6,-1.5) {$y$};
\node[false] (ny) at (.6,-1.5) {$\neg y$};
\node[true] (z) at (1.8,-1.5) {$z$};
\node[false] (nz) at (3,-1.5) {$\neg z$};
\foreach \v in {x,nx,y,ny,z,nz} {\draw (b)--(\v);}
\draw (x)--(nx); \draw (y)--(ny); \draw (z)--(nz);
\end{tikzpicture}
\end{document}
```

The palette triangle forces three different colours, which we **name** $T$ (green), $F$ (red), and $B$ (blue/base). No precolouring oracle is needed: any proper colouring gives these three reference vertices different colours. For each variable, connect $x$ and $\neg x$ to each other and to $B$. Neither can be blue, so one must be true and the other false. The example colouring is $x=F,y=T,z=T$; literal vertices are shared by all clauses that use them.

#### Clause gadget: enforce at least one true literal

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\tikzstyle{true}=[vertex,color=green]
\tikzstyle{false}=[vertex,color=red]
\tikzstyle{base}=[vertex,color=blue]
\begin{document}
\begin{tikzpicture}[thick]
\node[vertex] (l1) at (0,2.5) {$\ell_1$};
\node[vertex] (l2) at (2,2.5) {$\ell_2$};
\node[vertex] (l3) at (4,2.5) {$\ell_3$};
\node[vertex] (p1) at (0,1) {$p_1$};
\node[vertex] (p2) at (2,1) {$p_2$};
\node[vertex] (p3) at (4,1) {$p_3$};
\node[vertex] (q1) at (0,-.8) {$q_1$};
\node[vertex] (q2) at (2,-.8) {$q_2$};
\node[vertex] (q3) at (4,-.8) {$q_3$};
\node[true] (t) at (-1.8,-.8) {$T$};
\node[false] (f) at (5.8,-.8) {$F$};
\foreach \i in {1,2,3} {
  \draw (l\i)--(p\i)--(q\i);
  \draw (t)--(p\i);
}
\draw (t)--(q1)--(q2)--(q3)--(f);
\end{tikzpicture}
\end{document}
```

For each clause $(\ell_1\lor\ell_2\lor\ell_3)$, add **six fresh vertices** $p_1,p_2,p_3,q_1,q_2,q_3$ and the 13 edges shown. The inputs are existing literal vertices, already restricted to $T/F$ by the variable gadgets. $T,F$ are the shared palette vertices, not new copies. Palette-triangle and literal-to-$B$ edges are omitted in this local view. Auxiliary vertices may use **all three colours**; they are not additional Boolean variables.

#### Why an all-false clause cannot be coloured

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\tikzstyle{true}=[vertex,color=green]
\tikzstyle{false}=[vertex,color=red]
\tikzstyle{base}=[vertex,color=blue]
\begin{document}
\begin{tikzpicture}[thick]
\foreach \i/\pos in {1/0,2/2,3/4} {
  \node[false] (l\i) at (\pos,2.5) {$F$};
  \node[base] (p\i) at (\pos,1) {$B$};
}
\node[false] (q1) at (0,-.8) {$F$};
\node[true] (q2) at (2,-.8) {$T$};
\node[false] (q3) at (4,-.8) {$F$};
\node[true] (t) at (-1.8,-.8) {$T$};
\node[false] (f) at (5.8,-.8) {$F$};
\foreach \i in {1,2,3} {
  \draw (l\i)--(p\i)--(q\i);
  \draw (t)--(p\i);
}
\draw (t)--(q1)--(q2)--(q3);
\draw[red,very thick] (q3)--node[below] {conflict}(f);
\end{tikzpicture}
\end{document}
```

If all inputs are false, every $p_i$ touches both an $F$ input and the $T$ palette vertex, forcing $p_i=B$. Hence no $q_i$ can be blue. Starting at $T$, the bottom path is forced to alternate $T-F-T-F$, but its last vertex is adjacent to the fixed $F$ endpoint: **two adjacent reds**. The diagram shows a failed colouring, not a valid one.

#### Worked example: a true literal breaks the obstruction

For $C_1=(x\lor y\lor\neg z)$, use the same assignment as [3SAT](/labyrinth/notes/cs/cs341/3SAT): $x=F,y=T,z=T$. Its inputs are therefore $(F,T,F)$.

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\tikzstyle{true}=[vertex,color=green]
\tikzstyle{false}=[vertex,color=red]
\tikzstyle{base}=[vertex,color=blue]
\begin{document}
\begin{tikzpicture}[thick]
\node[false,label=above:{$x$}] (l1) at (0,2.5) {$F$};
\node[true,label=above:{$y$}] (l2) at (2,2.5) {$T$};
\node[false,label=above:{$\neg z$}] (l3) at (4,2.5) {$F$};
\node[base] (p1) at (0,1) {$B$};
\node[false] (p2) at (2,1) {$F$};
\node[base] (p3) at (4,1) {$B$};
\node[false] (q1) at (0,-.8) {$F$};
\node[base] (q2) at (2,-.8) {$B$};
\node[true] (q3) at (4,-.8) {$T$};
\node[true] (t) at (-1.8,-.8) {$T$};
\node[false] (f) at (5.8,-.8) {$F$};
\foreach \i in {1,2,3} {
  \draw (l\i)--(p\i)--(q\i);
  \draw (t)--(p\i);
}
\draw (t)--(q1)--(q2)--(q3)--(f);
\end{tikzpicture}
\end{document}
```

Because $y=T$, we may colour $p_2=F$ and $q_2=B$. That blue vertex breaks the forced red/green alternation, so the bottom path becomes $T-F-B-T-F$, with every edge properly coloured. More generally, choose any true input, colour its $p_i=F,q_i=B$, colour the other $p$ vertices blue, and alternate red/green on either side along the bottom path.

For the full example

$$
(x\lor y\lor\neg z)\land(x\lor\neg y\lor z)\land(\neg x)\land(y\lor z),
$$

attach a separate six-vertex gadget for each clause, reusing the literal and palette vertices. Pad shorter clauses by repeating literals: $(\neg x,\neg x,\neg x)$ and $(y,z,z)$. Repeated inputs attach to the **same literal vertex**, not independent copies.

| Clause | Input colours for $x=F,y=T,z=T$ | A true input to use |
| --- | --- | --- |
| $(x\lor y\lor\neg z)$ | $(F,T,F)$ | $y$ |
| $(x\lor\neg y\lor z)$ | $(F,F,T)$ | $z$ |
| $(\neg x\lor\neg x\lor\neg x)$ | $(T,T,T)$ | $\neg x$ |
| $(y\lor z\lor z)$ | $(T,T,T)$ | $y$ |

All four gadgets can be coloured simultaneously because their auxiliary vertices are disjoint and their shared inputs agree on one assignment.

**Why the reduction works:** a satisfying assignment colours the literal pairs and gives every clause gadget a true input, so all gadgets can be completed. Conversely, any proper 3-colouring gives complementary truth values to each variable pair; no clause can have three false inputs, by the obstruction above. Thus

$$
\phi\text{ is satisfiable}\iff G_\phi\text{ is 3-colourable}.
$$

There are $3+2n+6m$ vertices and $3+3n+13m$ edges, so the construction takes $O(n+m)$ time. Hence $\mathrm{3SAT}\leq_p\mathrm{3COL}$; since a colouring is polynomial-time verifiable, 3COL is NP-complete.

Source: [Princeton reduction slides, slides 53–56](https://www.cs.princeton.edu/~wayne/cs423/lectures/reductions-poly-4up.pdf).
