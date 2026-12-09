---
tags:
  - to_review
  - cs341/chapter5
  - cs/graph_algorithms
complete: false
next: /labyrinth/notes/cs/cs341/ford-fulkerson_algorithm
prev: /labyrinth/notes/cs/cs341/TSP

---
### Summary
Max flow algorithms

|                              | Time Complexity                    | Constraint | Type of Graph ADT |
| ---------------------------- | ---------------------------------- | ---------- | ----------------- |
| [ford-fulkerson algorithm](/labyrinth/notes/cs/cs341/ford-fulkerson_algorithm) | $O(E\cdot F)$                      |            |                   |
| [edmonds-karp algorithm](/labyrinth/notes/cs/cs341/edmonds-karp_algorithm)   | $O(V\cdot E^{2})$                  |            |                   |
| [dinic's algorithm](#)        | $O(V^2 \cdot E)$                   |            |                   |
| [push-relabel algorithm](#)   | $O(V^{3})$ or $O(V^{1.5} \cdot E)$ |            |                   |


### Concept
#### Flow network
s,t-flow
$$
\begin{aligned}
&s,t\text{-flow in }G\text{ with capacities on the edges }c(e) \\
&\text{is a set of values }f(e)\text{ such that:} \\
\\
&\quad\begin{aligned}
1) &&\text{Capacity constraint:}&&& \forall e \in E,\ 0\leq f(e)\leq c(e)\\
\\
2) &&\text{Flow conservation:}&&& \forall v \in V \setminus \{ s,t \}, \ f^\text{in}(v) = f^\text{out}(v)
\end{aligned}
\end{aligned}
$$

Decomposition of flows into paths



Induction on k

#### Edge disjoint paths


#### Residual graph
$$
c_f(u,v)=c(u,v)-f(u,v)
$$
- Forward residual edges permit additional flow
- Reverse residual edges permit cancellation
- An augmenting path has positive residual capacity on every edge
- Its bottleneck is the minimum residual capacity on the path

#### Cuts
- An $s$-$t$ cut partitions vertices into $S,T$ with $s\in S$ and $t\in T$
$$
c(S,T)=\sum_{u\in S,v\in T}c(u,v)
$$
- Every feasible flow is bounded by every cut capacity
- Research how residual reachability exposes a minimum cut

#### Max-flow min-cut theorem
- Maximum flow value equals minimum cut capacity
- No augmenting path characterizes maximum flow
- Separate theorem statement from algorithm-specific termination assumptions

#### Algorithms
- [ford-fulkerson algorithm](/labyrinth/notes/cs/cs341/ford-fulkerson_algorithm) chooses any augmenting path
- [edmonds-karp algorithm](/labyrinth/notes/cs/cs341/edmonds-karp_algorithm) chooses a shortest residual path with [BFS](/labyrinth/notes/cs/cs2040s/BFS)
- [dinic's algorithm](#) computes blocking flows in level graphs
- Compare general, integral, unit-capacity, and bipartite bounds

#### Research directions
- Derive [bipartite matching](#) and disjoint-path reductions
- Study circulation with demands and lower bounds
- Track reverse-edge indices and original capacities safely
- Connect [minimum cut](#) to closure and segmentation problems

### Diagram examples

#### A feasible flow that needs cancellation
Edge labels are $f/c$. All capacities are $1$; sending one unit along $s\to a\to b\to t$ gives $|f|=1$.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (a) at (2,1.2) {$a$};
\node[vertex] (b) at (2,-1.2) {$b$};
\node[vertex] (t) at (4,0) {$t$};
\draw[->] (s) -- node[above left] {$1/1$} (a);
\draw[->] (s) -- node[below left] {$0/1$} (b);
\draw[->] (a) -- node[right] {$1/1$} (b);
\draw[->] (a) -- node[above right] {$0/1$} (t);
\draw[->] (b) -- node[below right] {$1/1$} (t);
\end{tikzpicture}
\end{document}
```

#### Residual graph: a reverse edge enables augmentation
Labels are residual capacities; zero-capacity arcs are omitted. The green path $s\to b\to a\to t$ has bottleneck $1$; its reverse arc $b\to a$ cancels the original flow on $a\to b$.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (a) at (2,1.2) {$a$};
\node[vertex] (b) at (2,-1.2) {$b$};
\node[vertex] (t) at (4,0) {$t$};
\draw[->,gray] (a) -- node[above left] {$1$} (s);
\draw[->,green!60!black] (s) -- node[below left] {$1$} (b);
\draw[->,green!60!black] (b) -- node[right] {$1$} (a);
\draw[->,green!60!black] (a) -- node[above right] {$1$} (t);
\draw[->,gray] (t) -- node[below right] {$1$} (b);
\end{tikzpicture}
\end{document}
```

#### Maximum flow and a minimum cut
After augmentation, $|f|=2$. Labels are $f/c$; the dashed red line separates $S=\{s\}$ from $T=\{a,b,t\}$. The two outgoing cut edges have total capacity $2$, certifying optimality.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (a) at (2,1.2) {$a$};
\node[vertex] (b) at (2,-1.2) {$b$};
\node[vertex] (t) at (4,0) {$t$};
\draw[->] (s) -- node[above left] {$1/1$} (a);
\draw[->] (s) -- node[below left] {$1/1$} (b);
\draw[->] (a) -- node[right] {$0/1$} (b);
\draw[->] (a) -- node[above right] {$1/1$} (t);
\draw[->] (b) -- node[below right] {$1/1$} (t);
\draw[red,dashed] (0.9,-1.8) -- (0.9,1.8);
\node[red] at (0,1.8) {$S$};
\node[red] at (2,1.8) {$T$};
\end{tikzpicture}
\end{document}
```

#### Final residual graph: no augmenting path
Only positive residual capacities are shown. No arc leaves $s$, so the residual reachable set is exactly $S=\{s\}$, exposing the minimum cut above.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex]
\node[vertex] (s) at (0,0) {$s$};
\node[vertex] (a) at (2,1.2) {$a$};
\node[vertex] (b) at (2,-1.2) {$b$};
\node[vertex] (t) at (4,0) {$t$};
\draw[->] (a) -- node[above left] {$1$} (s);
\draw[->] (b) -- node[below left] {$1$} (s);
\draw[->] (a) -- node[right] {$1$} (b);
\draw[->] (t) -- node[above right] {$1$} (a);
\draw[->] (t) -- node[below right] {$1$} (b);
\end{tikzpicture}
\end{document}
```


#### Augmenting Paths

```
augment(P,f):
	for each edge e = uv in P:
		if e is a forward edge e = uv in G_f:
			f(e) <- f(e) + 1
		else:
			f(vu) <- f(vu) - 1
	
	return f
```

If P is an augmenting path in G wrt to f(= s,t-path in the residual G_f) then f' <- augment(P,f) is an s,t-flow of value, value(f') = value(f) + 1





#### Max Flow Min Cut Theorem
max s-t flow = capacity of min s-t cut




### Sources
- [CP-Algorithms max flow](https://cp-algorithms.com/graph/edmonds_karp.html)
- [Dinic CP-Algorithms](https://cp-algorithms.com/graph/dinic.html)
- [Algorithm Design](https://www.pearson.com/en-us/subject-catalog/p/algorithm-design/P200000003214)
