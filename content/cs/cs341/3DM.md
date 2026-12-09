---
tags: []
complete: false
prev: /labyrinth/notes/cs/cs341/3COL

---
### Concept

#### What is a perfect 3D matching?

Given three disjoint sets $A,B,C$ of equal size and allowed triples $\mathcal{T}\subseteq A\times B\times C$, choose triples that cover **every element exactly once**. Each chosen triple uses one element from each set.

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node at (0,3.2) {$A$}; \node at (2,3.2) {$B$}; \node at (4,3.2) {$C$};
\node[vertex] (a1) at (0,1.5) {$a_1$};
\node[vertex] (b1) at (2,2.4) {$b_1$};
\node[vertex] (c1) at (4,1.5) {$c_1$};
\node[vertex] (a2) at (0,-1.5) {$a_2$};
\node[vertex] (b2) at (2,-.6) {$b_2$};
\node[vertex] (c2) at (4,-1.5) {$c_2$};
\foreach \a/\b/\c in {a1/b1/c1,a2/b2/c2} {
  \draw[green!60!black] (\a)--(\b);
  \draw[green!60!black] (\b)--(\c);
  \draw[green!60!black] (\c)--(\a);
}
\end{tikzpicture}
\end{document}
```

The two green triangles represent the chosen triples $(a_1,b_1,c_1)$ and $(a_2,b_2,c_2)$: all six elements are covered once. **Throughout this note, a whole triangle is one allowed triple (a hyperedge)**. Its three sides are not independently selectable graph edges. “3D” refers to three sets, not spatial geometry.

#### Variable wheel: one consistent truth value

Suppose variable $x_i$ occurs $d_i$ times. For each occurrence $j$, create $u_{i,j}\in A$, $v_{i,j}\in B$, and two tips $t_{i,j},f_{i,j}\in C$. The tips represent positive and negative literal availability.

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node[vertex] (u1) at (-2,1) {$u_1$};
\node[vertex] (v1) at (0,2) {$v_1$};
\node[vertex] (u2) at (2,1) {$u_2$};
\node[vertex] (v2) at (2,-1) {$v_2$};
\node[vertex] (u3) at (0,-2) {$u_3$};
\node[vertex] (v3) at (-2,-1) {$v_3$};
\node[vertex] (f1) at (-2,3) {$f_1$};
\node[vertex] (t1) at (2,3) {$t_1$};
\node[vertex] (f2) at (4,0) {$f_2$};
\node[vertex] (t2) at (2,-3) {$t_2$};
\node[vertex] (f3) at (-2,-3) {$f_3$};
\node[vertex] (t3) at (-4,0) {$t_3$};
\foreach \a/\b/\c in {u1/v1/f1,u2/v2/f2,u3/v3/f3} {
  \draw[green!60!black] (\a)--(\b);
  \draw[green!60!black] (\b)--(\c);
  \draw[green!60!black] (\c)--(\a);
}
\foreach \a/\b/\c in {u2/v1/t1,u3/v2/t2,u1/v3/t3} {
  \draw[blue,dashed] (\a)--(\b);
  \draw[blue,dashed] (\b)--(\c);
  \draw[blue,dashed] (\c)--(\a);
}
\end{tikzpicture}
\end{document}
```

This is the wheel for $d_i=3$; the variable subscript $i$ is omitted. The only allowed triples involving its inner $u,v$ elements are

$$
\begin{aligned}
G_{i,j}&=(u_{i,j},v_{i,j},f_{i,j}) &&\text{(green: choose when }x_i=T\text{)},\\
H_{i,j}&=(u_{i,j+1},v_{i,j},t_{i,j}) &&\text{(blue dashed: choose when }x_i=F\text{)},
\end{aligned}
$$

where $j+1$ wraps around to $1$. Covering all inner elements forces **all green or all blue**, never a mixture: choosing $G_{i,j}$ uses $u_{i,j}$, blocking $H_{i,j-1}$ and forcing $G_{i,j-1}$, and so on around the wheel.

**Important inversion:** setting $x_i=T$ consumes all the $f$ tips and leaves the $t$ tips free; setting $x_i=F$ consumes all the $t$ tips and leaves the $f$ tips free. Thus only tips representing **true literals** remain available to clauses. “Free” here means not yet covered by a variable triple, not exempt from the final perfect matching.

#### Clause gadget: spend one available true-literal tip

For each clause $C_k$, create a fresh pair $a_k\in A,b_k\in B$. For each literal occurrence in that clause, allow $(a_k,b_k,t_{i,j})$ for a positive literal, or $(a_k,b_k,f_{i,j})$ for a negative literal. Each occurrence gets its own index $j$, even when the same literal appears elsewhere.

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=22pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node[vertex,color=red] (tx) at (0,2) {$t_{x,1}$};
\node[vertex,color=cyan] (ty) at (3,2) {$t_{y,1}$};
\node[vertex,color=red] (fz) at (6,2) {$f_{z,1}$};
\node[vertex] (a) at (1.5,-.5) {$a_1$};
\node[vertex] (b) at (4.5,-.5) {$b_1$};
\foreach \p in {tx,fz} {
  \draw[gray,dashed] (a)--(\p);
  \draw[gray,dashed] (\p)--(b);
}
\draw[green!60!black,very thick] (a)--(ty);
\draw[green!60!black,very thick] (ty)--(b);
\draw[green!60!black,very thick] (b)--(a);
\end{tikzpicture}
\end{document}
```

For $C_1=(x\lor y\lor\neg z)$ and $x=F,y=T,z=T$, the red-tinted tips $t_{x,1},f_{z,1}$ are already covered by variable triples. The cyan tip $t_{y,1}$ is free, so choose the green triple $(a_1,b_1,t_{y,1})$. All three clause triples share $a_1,b_1$, so **exactly one** must be selected. If all literals are false, every candidate tip is already covered and the clause pair cannot be matched.

#### Garbage collection: cover every remaining tip

Let $D=\sum_i d_i$ be the total number of literal occurrences and $m$ the number of clauses. The variable triples leave $D$ tips free; the clause triples consume $m$ of them. Create $D-m$ fresh cleanup pairs $g_r\in A,h_r\in B$. For **every** tip $p\in C$, allow $(g_r,h_r,p)$.

```tikz
\usepackage{tikz}
\tikzstyle{vertex}=[draw,circle,minimum size=22pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick]
\node[vertex] (p1) at (0,2) {$p_1$};
\node[vertex,fill=cyan!20] (p2) at (3,2) {$p_2$};
\node[vertex] (p3) at (6,2) {$p_3$};
\node[vertex] (g) at (1.5,-.5) {$g_r$};
\node[vertex] (h) at (4.5,-.5) {$h_r$};
\foreach \p in {p1,p3} {
  \draw[gray,dashed] (g)--(\p);
  \draw[gray,dashed] (\p)--(h);
}
\draw[blue,very thick] (g)--(p2);
\draw[blue,very thick] (p2)--(h);
\draw[blue,very thick] (h)--(g);
\end{tikzpicture}
\end{document}
```

One cleanup pair can absorb **any one** still-uncovered tip; the blue triangle chooses $p_2$. Only three alternatives are shown, but the construction includes all $2D$ tips for every cleanup pair. Assign the $D-m$ leftover tips bijectively to these pairs. Cleanup never repairs a false clause: cleanup triples contain no clause elements $a_k,b_k$.

#### Worked example: the same formula

Use the formula from [3SAT](/labyrinth/notes/cs/cs341/3SAT):

$$
\underbrace{(x\lor y\lor\neg z)}_{C_1}\land
\underbrace{(x\lor\neg y\lor z)}_{C_2}\land
\underbrace{(\neg x)}_{C_3}\land
\underbrace{(y\lor z)}_{C_4}.
$$

Each variable has three occurrences, ordered by clause: $x$ occurs in $C_1,C_2,C_3$, and $y,z$ in $C_1,C_2,C_4$. Thus there are three copies of the wheel shown above, with $D=9,m=4$. Short clauses work directly; no padding is needed.

For $x=F,y=T,z=T$, choose the three blue variable triples for $x$ and the three green variable triples for each of $y,z$. The nine free tips are $f_{x,1},f_{x,2},f_{x,3}$, $t_{y,1},t_{y,2},t_{y,3}$, and $t_{z,1},t_{z,2},t_{z,3}$.

| Clause | Chosen triple | True literal |
| --- | --- | --- |
| $C_1$ | $(a_1,b_1,t_{y,1})$ | $y$ |
| $C_2$ | $(a_2,b_2,t_{z,2})$ | $z$ |
| $C_3$ | $(a_3,b_3,f_{x,3})$ | $\neg x$ |
| $C_4$ | $(a_4,b_4,t_{y,3})$ | $y$ |

The remaining tips are $f_{x,1},f_{x,2},t_{y,2},t_{z,1},t_{z,3}$: match these to the five cleanup pairs, one per pair. In total, select **9 variable + 4 clause + 5 cleanup = 18 triples**, covering all $54$ elements once.

**Why the reduction works:** a satisfying assignment selects a consistent pattern in each wheel, leaves an available true tip for every clause, and lets cleanup cover the leftovers. Conversely, every perfect matching must cover the inner wheel elements using a consistent pattern, which defines an assignment; every clause pair then needs a free tip representing a true literal. Therefore

$$
\phi\text{ is satisfiable}\iff\text{the constructed instance has a perfect 3D matching}.
$$

Each of $A,B,C$ has $2D$ elements: $A$ and $B$ each have $D$ wheel elements, $m$ clause elements, and $D-m$ cleanup elements; $C$ has $2D$ tips. There are $2D$ variable triples, $D$ clause triples, and $2D(D-m)$ cleanup triples, so this construction has polynomial size $O(D^2)$. A proposed matching is polynomial-time verifiable, hence $\mathrm{3SAT}\leq_p\mathrm{3DM}$ and perfect 3DM is NP-complete.

Source for the wheel/clause/cleanup construction: [MIT 6.046J, Lecture 16, pp. 5–6](https://ocw.mit.edu/courses/6-046j-design-and-analysis-of-algorithms-spring-2015/f2829e57caade7e7f21d765b8e7b9058_MIT6_046JS15_lec16.pdf). The notation here groups literal tips in $C$.
