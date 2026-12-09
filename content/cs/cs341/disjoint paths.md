---
tags:
  - cs341/chapter5
complete: false
prev: /labyrinth/notes/cs/cs341/ford-fulkerson_algorithm
next: /labyrinth/notes/cs/cs341/polynomial-time_reductions

---
### Concept
#### Edge-Disjoint paths
capacity 1 to each edge, solve max flow on this capacity 1 graph

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1.5,1.8) {Directed graph};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (u) at (1.5,1) {$u$};
\node[vertex] (v) at (1.5,-1) {$v$};
\node[vertex] (t) at (3,0) {$t$};
\draw[->] (s)--(u); \draw[->] (s)--(v);
\draw[->] (u)--(t); \draw[->] (v)--(t); \draw[->] (u)--(v);
\node at (4,0) {$\Longrightarrow$};
\begin{scope}[xshift=5cm]
\node at (1.5,1.8) {Unit-capacity network};
\node[vertex] (S) at (0,0) {$s$};
\node[vertex] (U) at (1.5,1) {$u$};
\node[vertex] (V) at (1.5,-1) {$v$};
\node[vertex] (T) at (3,0) {$t$};
\draw[->,green!60!black] (S)--node[above left] {$1$}(U);
\draw[->,green!60!black] (U)--node[above right] {$1$}(T);
\draw[->,blue] (S)--node[below left] {$1$}(V);
\draw[->,blue] (V)--node[below right] {$1$}(T);
\draw[->,gray] (U)--node[right] {$1$}(V);
\end{scope}
\end{tikzpicture}
\end{document}
```

Each arc gets capacity $1$. Green is $s\to u\to t$ and blue is $s\to v\to t$: an integral flow of value $2$ gives two edge-disjoint paths. Ignore any flow cycles when extracting paths; integrality is what lets us count whole paths.


#### Vertex-Disjoint paths

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (2,2) {Split every internal vertex};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (ui) at (1.5,1) {$u_i$};
\node[vertex] (uo) at (3,1) {$u_o$};
\node[vertex] (vi) at (1.5,-1) {$v_i$};
\node[vertex] (vo) at (3,-1) {$v_o$};
\node[vertex] (t) at (4.5,0) {$t$};
\draw[->,red] (ui)--node[above] {$1$}(uo);
\draw[->,red] (vi)--node[below] {$1$}(vo);
\draw[->] (s)--node[above left] {$\infty$}(ui);
\draw[->] (s)--node[below left] {$\infty$}(vi);
\draw[->] (uo)--node[above right] {$\infty$}(t);
\draw[->] (vo)--node[below right] {$\infty$}(t);
\draw[->] (uo)--node[right] {$\infty$}(vi);
\end{tikzpicture}
\end{document}
```

This transforms the same directed graph above: $u$ becomes $u_i\to u_o$, and similarly for $v$. Redirect each old arc $p\to q$ to $p_o\to q_i$; leave $s,t$ unsplit. The red capacity-$1$ arcs are the **vertex bottlenecks**: all paths using $u$ must cross the same arc. Other arcs may have capacity $\infty$ (or a sufficiently large finite bound). Thus paths may share $s,t$, but no internal vertex.


#### Edge-Disjoint Undirected
turn into directed graph with both directions
ensure that both directions are not used at the same time - check for cycles

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1.5,1.8) {Undirected};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (u) at (1.5,1) {$u$};
\node[vertex] (v) at (1.5,-1) {$v$};
\node[vertex] (t) at (3,0) {$t$};
\draw (s)--(u)--(t)--(v)--(s); \draw (u)--(v);
\node at (4,0) {$\Longrightarrow$};
\begin{scope}[xshift=5cm]
\node at (1.5,1.8) {Each arc has capacity 1};
\node[vertex] (S) at (0,0) {$s$};
\node[vertex] (U) at (1.5,1) {$u$};
\node[vertex] (V) at (1.5,-1) {$v$};
\node[vertex] (T) at (3,0) {$t$};
\foreach \a/\b in {S/U,U/T,T/V,V/S,U/V} {
\draw[->] (\a) to[bend left=14] (\b);
\draw[->] (\b) to[bend left=14] (\a);
}
\end{scope}
\end{tikzpicture}
\end{document}
```

Replace every undirected edge $\{p,q\}$ by **two original arcs**, $p\to q$ and $q\to p$, each of capacity $1$ (not merely a residual reverse arc).

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (1.5,2) {Before cancellation};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (u) at (1.5,1) {$u$};
\node[vertex] (v) at (1.5,-1) {$v$};
\node[vertex] (t) at (3,0) {$t$};
\draw[->,green!60!black] (s)--(u);
\draw[->,green!60!black] (u) to[bend left=22] (v);
\draw[->,green!60!black] (v)--(t);
\draw[->,blue] (s)--(v);
\draw[->,blue] (v) to[bend left=22] (u);
\draw[->,blue] (u)--(t);
\node at (4,0) {$\Longrightarrow$};
\begin{scope}[xshift=5cm]
\node at (1.5,2) {Same flow value: 2};
\node[vertex] (S) at (0,0) {$s$};
\node[vertex] (U) at (1.5,1) {$u$};
\node[vertex] (V) at (1.5,-1) {$v$};
\node[vertex] (T) at (3,0) {$t$};
\draw[->,green!60!black] (S)--(U); \draw[->,green!60!black] (U)--(T);
\draw[->,blue] (S)--(V); \draw[->,blue] (V)--(T);
\draw[dashed,gray] (U)--node[right] {$0$}(V);
\end{scope}
\end{tikzpicture}
\end{document}
```

**The catch when reading off paths:** green $s\to u\to v\to t$ and blue $s\to v\to u\to t$ use distinct directed arcs, but share the undirected edge $\{u,v\}$. Cancel one unit on both $u\to v$ and $v\to u$: inflow and outflow at both vertices decrease equally, so the flow value stays $2$. Re-extract paths to obtain $s\to u\to t$ and $s\to v\to t$. The reduction is valid; the unprocessed path decomposition is the problem.



#### Vertex-Disjointed undirected
convert to directed graph as above? but?


what is the catch?

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (2,2) {Bidirect first, then split};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (ui) at (1.5,1) {$u_i$};
\node[vertex] (uo) at (3,1) {$u_o$};
\node[vertex] (vi) at (1.5,-1) {$v_i$};
\node[vertex] (vo) at (3,-1) {$v_o$};
\node[vertex] (t) at (4.5,0) {$t$};
\draw[->,red] (ui)--node[above] {$1$}(uo);
\draw[->,red] (vi)--node[below] {$1$}(vo);
\draw[->] (uo)--node[pos=.3,right] {$\infty$}(vi);
\draw[->] (vo)--node[pos=.3,right] {$\infty$}(ui);
\draw[->] (s)--(ui); \draw[->] (uo) to[bend right=30] (s);
\draw[->] (s)--(vi); \draw[->] (vo) to[bend left=30] (s);
\draw[->] (uo)--(t); \draw[->] (t) to[bend right=30] (ui);
\draw[->] (vo)--(t); \draw[->] (t) to[bend left=30] (vi);
\node at (2.25,-2.1) {All black arcs: capacity $\infty$};
\end{tikzpicture}
\end{document}
```

This is the same undirected diamond with its middle edge. The old edge $\{u,v\}$ becomes $u_o\to v_i$ and $v_o\to u_i$. **Do not add reverse arcs to the red split arcs**: every visit to $u$ must pass through $u_i\to u_o$. Bidirecting alone still allows paths to share vertices; splitting enforces internal vertex-disjointness. After discarding flow cycles, the red capacity-$1$ arcs also prevent two paths from using $\{u,v\}$ in opposite directions, since both would have to use both internal vertices.


#### Max Bipartite Matching

$O(nm)$

The existing graph above contains the odd cycle $s-a-h-i-j-s$, so it is **not bipartite as drawn**. The following separate example illustrates the bipartite reduction without changing that graph.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node at (0,2.3) {$L$}; \node at (1.8,2.3) {$R$};
\node[vertex] (a) at (0,1.5) {$a$};
\node[vertex] (b) at (0,0) {$b$};
\node[vertex] (c) at (0,-1.5) {$c$};
\node[vertex] (x) at (1.8,1.5) {$x$};
\node[vertex] (y) at (1.8,0) {$y$};
\node[vertex] (z) at (1.8,-1.5) {$z$};
\draw[green!60!black,very thick] (a)--(x); \draw (b)--(x);
\draw[green!60!black,very thick] (c)--(y); \draw (c)--(z);
\node at (2.8,0) {$\Longrightarrow$};
\begin{scope}[xshift=4cm]
\node at (2.25,2.3) {Every arc has capacity 1};
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (A) at (1.5,1.5) {$a$};
\node[vertex] (B) at (1.5,0) {$b$};
\node[vertex] (C) at (1.5,-1.5) {$c$};
\node[vertex] (X) at (3,1.5) {$x$};
\node[vertex] (Y) at (3,0) {$y$};
\node[vertex] (Z) at (3,-1.5) {$z$};
\node[vertex] (t) at (4.5,0) {$t$};
\draw[->,green!60!black] (s)--(A); \draw[->,green!60!black] (A)--(X); \draw[->,green!60!black] (X)--(t);
\draw[->,green!60!black] (s)--(C); \draw[->,green!60!black] (C)--(Y); \draw[->,green!60!black] (Y)--(t);
\draw[->] (s)--(B); \draw[->] (B)--(X);
\draw[->] (C)--(Z); \draw[->] (Z)--(t);
\end{scope}
\end{tikzpicture}
\end{document}
```

Orient original edges $L\to R$, add $s\to L$ and $R\to t$, and give every arc capacity $1$. The green matching $\{ax,cy\}$ becomes two unit-flow paths. The arcs next to $s$ and $t$ enforce “at most one matched edge per vertex”; $a,b$ compete for $x$, while $y,z$ compete for $c$, so no third match is possible.


#### Minimum Bipartite Vertex Cover

vertex-disjoint path
max # of vertex-disjoint path = min vertex boundary size

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (a) at (2,1.5) {$a$};
\node[vertex] (b) at (2,0) {$b$};
\node[vertex,draw=red,text=red] (c) at (2,-1.5) {$c$};
\node[vertex,draw=red,text=red] (x) at (4,1.5) {$x$};
\node[vertex] (y) at (4,0) {$y$};
\node[vertex] (z) at (4,-1.5) {$z$};
\node[vertex] (t) at (6,0) {$t$};
\draw[->] (s)--node[above left] {$1$}(a);
\draw[->] (s)--node[above] {$1$}(b);
\draw[->,red] (s)--node[below left] {$1$}(c);
\draw[->] (a)--node[above] {$\infty$}(x);
\draw[->] (b)--node[above left] {$\infty$}(x);
\draw[->] (c)--node[above left] {$\infty$}(y);
\draw[->] (c)--node[below] {$\infty$}(z);
\draw[->,red] (x)--node[above right] {$1$}(t);
\draw[->] (y)--node[above] {$1$}(t);
\draw[->] (z)--node[below right] {$1$}(t);
\draw[dashed,blue,very thick] (1,-2.2)--(1,-.8)--(3,-.8)--(3,.8)--(5,.8)--(5,2.2);
\node[blue] at (1,2.2) {$S=\{s,a,b,x\}$};
\node[blue] at (4.7,-2.2) {$T=\{c,y,z,t\}$};
\end{tikzpicture}
\end{document}
```

For vertex cover, use the same bipartite graph but give the **middle arcs capacity $\infty$**, keeping the outer arcs at $1$. The blue dashed line is an $s$–$t$ cut: only $s\to c$ and $x\to t$ cross from $S$ to $T$, so its capacity is $2$. These two red arcs select the red vertices $c,x$: every original edge touches one of them. In general the cover is $(L\cap T)\cup(R\cap S)$; infinite middle capacities prevent a minimum cut from leaving an original edge uncovered. Here $\infty$ can be replaced by $4$, larger than the size-$3$ cut that removes all left vertices.

**What “minimum vertex boundary size” means here:** count the fewest **internal vertices**, not edges, whose removal blocks every $s$–$t$ path. Deleting $c,x$ in this diagram does exactly that: $a,b$ lead only to the deleted $x$, and $y,z$ can only be reached through the deleted $c$. No single deletion suffices, because $s\to a\to x\to t$ and $s\to c\to y\to t$ have disjoint internal vertices. Thus the minimum separator has size $2$, equal to the maximum number of internally vertex-disjoint paths. Here this separator is also a vertex cover: every path has the form $s\to\ell\to r\to t$, so blocking all such paths is exactly choosing an endpoint of every original edge. The shared endpoints $s,t$ are **not** eligible for deletion.


#### Konig's Theorem
the max matching size in bipartite graph G = min vertex cover size in G


#### League Champions
Input: 
1. number of wins that "my" team can win till the end of the season
2. how many wins all the other teams have right now
3. number of games between team [i,j]

Output: yes/no: whether if its possible for my team to have the max number of wins at the end of the season

#### Project Selection
Input:
1. n projects with p_i = profit of project i, and R_i = equipment required for project i
2. m pieces of equipment with c_j = cost to buy equipment j, equipment can be reused between projects

Output: set of projects that maximise profits

