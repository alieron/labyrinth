---
tags:
  - cs341/chapter6
complete: false
prev: /labyrinth/notes/cs/cs341/NP-completeness
next: /labyrinth/notes/cs/cs341/3COL

---
### Concept

#### Hamiltonian cycle versus Hamiltonian path

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1,2) {Hamiltonian cycle};
\node[vertex] (a) at (0,1) {$a$};
\node[vertex] (b) at (2,1) {$b$};
\node[vertex] (c) at (2,-1) {$c$};
\node[vertex] (d) at (0,-1) {$d$};
\draw[->,green!60!black] (a)--(b);
\draw[->,green!60!black] (b)--(c);
\draw[->,green!60!black] (c)--(d);
\draw[->,green!60!black] (d)--(a);
\draw[->,gray] (a)--(c);
\begin{scope}[xshift=5cm]
\node at (1,2) {Hamiltonian path only};
\node[vertex] (a2) at (0,1) {$a$};
\node[vertex] (b2) at (2,1) {$b$};
\node[vertex] (c2) at (2,-1) {$c$};
\node[vertex] (d2) at (0,-1) {$d$};
\draw[->,green!60!black] (a2)--(b2);
\draw[->,green!60!black] (b2)--(c2);
\draw[->,green!60!black] (c2)--(d2);
\draw[->,gray] (a2)--(c2);
\end{scope}
\end{tikzpicture}
\end{document}
```

A **Hamiltonian cycle** visits every vertex exactly once before returning to the start: green $a\to b\to c\to d\to a$ on the left. It need not use every edge (the gray chord is unused). On the right, $a\to b\to c\to d$ is a Hamiltonian **path**, but there is no cycle because $d$ has no outgoing arc. In directed graphs, all arrows must be respected. Unlike an Eulerian circuit, the requirement is about **vertices**, not edges.

#### 3SAT to directed Hamiltonian cycle: choose a direction

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (q0) at (2.5,1.5) {$q_0$};
\node[vertex] (q1) at (2.5,-1) {$q_1$};
\node[vertex] (q2) at (2.5,-3) {$q_2$};
\node[vertex] (q3) at (2.5,-5.5) {$q_3$};
\foreach \r/\h in {x/0,y/-2,z/-4} {
  \node at (-.8,\h) {$\r$};
  \foreach \k in {0,...,5} {
    \node[vertex] (\r\k) at (\k,\h) {};
  }
  \foreach \k in {0,...,4} {
    \pgfmathtruncatemacro{\next}{\k+1}
    \draw[->] (\r\k) to[bend left=15] (\r\next);
    \draw[->] (\r\next) to[bend left=15] (\r\k);
  }
}
\foreach \p/\r/\q in {q0/x/q1,q1/y/q2,q2/z/q3} {
  \draw[->] (\p)--(\r0); \draw[->] (\p)--(\r5);
  \draw[->] (\r0)--(\q); \draw[->] (\r5)--(\q);
}
\draw[->,blue] (q3)--(7,-5.5)--(7,1.5)--(q0);
\node[blue,right] at (7,-2) {close the cycle};
\node at (2.5,-6.3) {Rightwards = true; leftwards = false};
\end{tikzpicture}
\end{document}
```

Give each variable a bidirected row. A cycle enters either endpoint from $q_{i-1}$, traverses the whole row, then leaves its other endpoint for $q_i$. **Left-to-right means true; right-to-left means false.** The blue arc $q_3\to q_0$ closes the cycle. This miniature backbone has six vertices per row; the actual construction below expands each row to reserve a separate slot for every clause.

#### Clause vertices: a detour only in the satisfying direction

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\foreach \shift/\kind in {0/positive,6/negative} {
\begin{scope}[xshift=\shift cm]
\node at (1.95,2.2) {\kind\ literal};
\node[vertex] (g\kind) at (0,0) {$g$};
\node[vertex] (a\kind) at (1.3,0) {$a$};
\node[vertex] (b\kind) at (2.6,0) {$b$};
\node[vertex] (h\kind) at (3.9,0) {$h$};
\node[vertex,draw=red] (c\kind) at (1.95,1.3) {$C_j$};
\foreach \u/\v in {g/a,a/b,b/h} {
  \draw[->] (\u\kind) to[bend left=15] (\v\kind);
  \draw[->] (\v\kind) to[bend left=15] (\u\kind);
}
\node at (1.95,-.8) {$g,a,b,h$ are consecutive row vertices};
\end{scope}
}
\draw[->,green!60!black] (apositive)--(cpositive);
\draw[->,green!60!black] (cpositive)--(bpositive);
\draw[->,green!60!black] (bnegative)--(cnegative);
\draw[->,green!60!black] (cnegative)--(anegative);
\end{tikzpicture}
\end{document}
```

For each clause $C_j$, add **one shared clause vertex**, not one per literal. If $x_i$ occurs positively, add $a_{ij}\to C_j\to b_{ij}$; if it occurs negatively, add $b_{ij}\to C_j\to a_{ij}$. These green detours agree with the row's traversal exactly when that literal is true. Keep the direct row arcs too: a satisfied clause only needs **one** of its true literals to visit its clause vertex.

**The guard detail:** with $m$ clauses, row $i$ has vertices $v_{i,0},\ldots,v_{i,3m+2}$. For clause $j$, use $a_{ij}=v_{i,3j-1}$ and $b_{ij}=v_{i,3j}$. Their outside neighbours $g=v_{i,3j-2}$ and $h=v_{i,3j+1}$ have no clause connections. These guards force a detour to return through its matching port: returning elsewhere would strand the skipped port or force a separate 2-cycle with its guard. Thus a clause cannot be used as a shortcut to switch rows or truth values. Every adjacent row pair has an arc in **each** direction; the guards are real vertices, not omitted edges.

#### Worked example: a satisfying assignment becomes a cycle

Use the same formula as [3SAT](/labyrinth/notes/cs/cs341/3SAT):

$$
\phi=\underbrace{(x\lor y\lor\neg z)}_{C_1}\land
\underbrace{(x\lor\neg y\lor z)}_{C_2}\land
\underbrace{(\neg x)}_{C_3}\land
\underbrace{(y\lor z)}_{C_4}.
$$

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (q0) at (5.15,2.7) {$q_0$};
\node[vertex] (q1) at (5.15,-1.5) {$q_1$};
\node[vertex] (q2) at (5.15,-4.5) {$q_2$};
\node[vertex] (q3) at (5.15,-8) {$q_3$};
\foreach \r/\h in {x/0,y/-3,z/-6} {
  \foreach \k/\pos in {2/.6,3/1.8,5/3.3,6/4.5,8/6,9/7.2,11/8.7,12/9.9} {
    \node[vertex,font=\scriptsize] (\r\k) at (\pos,\h) {$\k$};
  }
  \foreach \k/\pos in {0/-1.1,1/-.35,4/2.55,7/5.25,10/7.95,13/10.65,14/11.4} {
    \node[draw,circle,fill=gray,minimum size=4pt,inner sep=0pt] (\r\k) at (\pos,\h) {};
  }
  \foreach \k in {0,...,13} {
    \pgfmathtruncatemacro{\next}{\k+1}
    \draw[->,gray,thin] (\r\k) to[bend left=15] (\r\next);
    \draw[->,gray,thin] (\r\next) to[bend left=15] (\r\k);
  }
}
\node[left] at (-1.5,0) {$x=F\quad\leftarrow$};
\node[left] at (-1.5,-3) {$y=T\quad\rightarrow$};
\node[left] at (-1.5,-6) {$z=T\quad\rightarrow$};
\foreach \p/\r/\q in {q0/x/q1,q1/y/q2,q2/z/q3} {
  \draw[->,gray,thin] (\p)--(\r0); \draw[->,gray,thin] (\p)--(\r14);
  \draw[->,gray,thin] (\r0)--(\q); \draw[->,gray,thin] (\r14)--(\q);
}
\node[vertex,draw=red] (c1) at (1.2,-1.5) {$C_1$};
\node[vertex,draw=red] (c2) at (3.9,-4.5) {$C_2$};
\node[vertex,draw=red] (c3) at (6.6,1.25) {$C_3$};
\node[vertex,draw=red] (c4) at (9.3,-1.5) {$C_4$};
\foreach \a/\c/\b in {x2/c1/x3,y2/c1/y3,z3/c1/z2,x5/c2/x6,y6/c2/y5,z5/c2/z6,x9/c3/x8,y11/c4/y12,z11/c4/z12} {
  \draw[->,gray,thin] (\a) to[bend left=12] (\c);
  \draw[->,gray,thin] (\c) to[bend left=12] (\b);
}
\foreach \k in {0,1,2,3,4,5,6,7,9,10,11,12,13} {
  \pgfmathtruncatemacro{\next}{\k+1}
  \draw[->,green!60!black] (x\next) to[bend left=15] (x\k);
}
\foreach \k in {0,1,3,4,5,6,7,8,9,10,12,13} {
  \pgfmathtruncatemacro{\next}{\k+1}
  \draw[->,green!60!black] (y\k) to[bend left=15] (y\next);
}
\foreach \k in {0,1,2,3,4,6,7,8,9,10,11,12,13} {
  \pgfmathtruncatemacro{\next}{\k+1}
  \draw[->,green!60!black] (z\k) to[bend left=15] (z\next);
}
\foreach \a/\c/\b in {x9/c3/x8,y2/c1/y3,y11/c4/y12,z5/c2/z6} {
  \draw[->,green!60!black] (\a) to[bend left=12] (\c);
  \draw[->,green!60!black] (\c) to[bend left=12] (\b);
}
\foreach \a/\b in {q0/x14,x0/q1,q1/y0,y14/q2,q2/z0,z14/q3} {
  \draw[->,green!60!black] (\a)--(\b);
}
\draw[->,green!60!black] (q3)--(12.5,-8)--(12.5,2.7)--(q0);
\end{tikzpicture}
\end{document}
```

Gray arcs are available but unused; green arcs form **one Hamiltonian cycle**. Each row shows **eight large clause-port circles**: the pairs $(2,3),(5,6),(8,9),(11,12)$. The seven small dots retain the guard and endpoint vertices, so there are still $15$ actual vertices per row, numbered $0$–$14$. Two ports per clause account for the literal detours, but deleting the other vertices would remove the guard guarantee used above. Small dots are vertices; crossings without a circle or dot are not. The wider spacing within each port pair leaves room for both arrowheads.

Follow green from $q_0$: traverse $x$ **right-to-left**, visiting $C_3$ via $\neg x$; traverse $y$ **left-to-right**, visiting $C_1$ and $C_4$ via $y$; traverse $z$ **left-to-right**, visiting $C_2$ via $z$; then return through $q_3\to q_0$. This is $x=F,y=T,z=T$. Every row vertex, connector, and clause vertex is visited exactly once. If instead $x=T$, the singleton clause $C_3=(\neg x)$ cannot be visited by a valid row traversal.

**Why this is a reduction:** a satisfying assignment chooses row directions and one true-literal detour per clause, producing a Hamiltonian cycle. Conversely, guards force any Hamiltonian cycle to traverse each row consistently; visiting every clause vertex then certifies at least one true literal in each clause. Therefore

$$
\phi\text{ is satisfiable}\iff G_\phi\text{ has a directed Hamiltonian cycle}.
$$

The construction has $n(3m+3)+(n+1)+m=O(nm)$ vertices and polynomially many arcs. Thus $\mathrm{3SAT}\leq_p\mathrm{Directed\ Hamiltonian\ Cycle}$. A proposed cycle is also polynomial-time verifiable, so directed Hamiltonian cycle is NP-complete. Clauses with one or two literals work unchanged, as in this example.

Source for the guarded-row construction: [Princeton reduction slides, slides 42–46](https://www.cs.princeton.edu/~wayne/cs423/lectures/reductions-poly-4up.pdf).


#### DHC to HC

Replace each directed vertex $v$ by an **undirected three-vertex path** $v_i-v_m-v_o$ (input, middle, output). For every original arc $u\to v$, add the undirected edge $u_o-v_i$. Incoming arcs therefore attach only to input ports, and outgoing arcs only to output ports.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1.4,1) {Original directed path};
\node[vertex] (u) at (0,0) {$u$};
\node[vertex] (v) at (1.4,0) {$v$};
\node[vertex] (w) at (2.8,0) {$w$};
\draw[->] (u)--(v);
\draw[->] (v)--(w);
\node at (3.8,0) {$\Longrightarrow$};
\node at (7.8,1) {Undirected replacement};
\node[vertex] (uo) at (5,0) {$u_o$};
\node[vertex] (vi) at (6.4,0) {$v_i$};
\node[vertex,fill=cyan!20] (vm) at (7.8,0) {$v_m$};
\node[vertex] (vo) at (9.2,0) {$v_o$};
\node[vertex] (wi) at (10.6,0) {$w_i$};
\draw[green!60!black] (uo)--(vi);
\draw (vi)--(vm)--(vo);
\draw[green!60!black] (vo)--(wi);
\node at (7.8,-1) {Middle vertex has degree 2};
\end{tikzpicture}
\end{document}
```

The green edges encode the old arcs $u\to v$ and $v\to w$; $u_o,w_i$ belong to their own gadgets, whose remaining vertices are omitted in this local view. The cyan middle vertex has **exactly two neighbours**, so a Hamiltonian cycle must use both $v_i-v_m$ and $v_m-v_o$. It must traverse the entire gadget consecutively: it cannot enter through one incoming connection and leave through another without visiting the middle.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1,2.7) {Directed graph $D$};
\node[vertex] (a) at (0,1.8) {$a$};
\node[vertex] (b) at (2,-1) {$b$};
\node[vertex] (c) at (0,-3.8) {$c$};
\draw[->,green!60!black] (a)--(b);
\draw[->,green!60!black] (b)--(c);
\draw[->,green!60!black] (c) to[bend left=15] (a);
\draw[->,gray,dashed] (a) to[bend left=15] (c);
\node at (3.2,-1) {$\Longrightarrow$};
\begin{scope}[xshift=6cm]
\node at (.8,2.7) {Undirected graph $G$};
\node[vertex] (ai) at (-1.4,1.8) {$a_i$};
\node[vertex,fill=cyan!20] (am) at (0,1.8) {$a_m$};
\node[vertex] (ao) at (1.4,1.8) {$a_o$};
\node[vertex] (bi) at (3,.6) {$b_i$};
\node[vertex,fill=cyan!20] (bm) at (3,-.8) {$b_m$};
\node[vertex] (bo) at (3,-2.2) {$b_o$};
\node[vertex] (ci) at (1.4,-3.8) {$c_i$};
\node[vertex,fill=cyan!20] (cm) at (0,-3.8) {$c_m$};
\node[vertex] (co) at (-1.4,-3.8) {$c_o$};
\draw[green!60!black] (ai)--(am)--(ao)--(bi)--(bm)--(bo)--(ci)--(cm)--(co)--(ai);
\draw[gray,dashed] (ao)--(ci);
\end{scope}
\end{tikzpicture}
\end{document}
```

The green directed cycle $a\to b\to c\to a$ expands to the green undirected cycle

$$
a_i-a_m-a_o-b_i-b_m-b_o-c_i-c_m-c_o-a_i.
$$

The unused gray arc $a\to c$ becomes the unused gray edge $a_o-c_i$. **Every edge on the right is undirected**; direction is enforced by how the gadgets connect, not by hidden arrowheads.

**Why it works in reverse:** choose a traversal direction for an undirected Hamiltonian cycle so that one gadget is traversed input–middle–output. From its output, every external edge leads to another gadget's input, forcing that gadget to be traversed input–middle–output too. This propagates around the whole cycle. Contracting each three-vertex path then gives a directed Hamiltonian cycle in $D$. Traversing the undirected cycle the other way simply reverses this reading; it does not allow individual gadgets to choose inconsistent directions.

**Why not just erase the arrows?** The acyclic digraph with arcs $a\to b$, $b\to c$, $a\to c$ has no directed Hamiltonian cycle, but erasing its arrows creates an undirected triangle, which does. The middle vertices prevent this false positive.

Thus $D$ has a directed Hamiltonian cycle **if and only if** $G$ has an undirected Hamiltonian cycle. The construction uses $3|V|$ vertices and $2|V|+|E|$ edges, and takes $O(|V|+|E|)$ time. Together with the previous reduction:

$$
\mathrm{3SAT}\leq_p\mathrm{Directed\ Hamiltonian\ Cycle}\leq_p\mathrm{Hamiltonian\ Cycle}.
$$

Source: [Princeton reduction slides, slides 39–40](https://www.cs.princeton.edu/~wayne/cs423/lectures/reductions-poly-4up.pdf).
