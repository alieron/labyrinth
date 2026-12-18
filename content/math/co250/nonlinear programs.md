---
tags:
  - co250/chapter1
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/shortest_path_IP
next: /labyrinth/notes/math/co250/LP_outcomes
succ: "[convex nonlinear programs](/labyrinth/notes/math/co250/convex_nonlinear_programs)"
---
### Summary
Interesting constraints

| Constraint                               | Function              |
| ---------------------------------------- | --------------------- |
| binary integrality, $x_{j}\in \{ 0,1 \}$ | $x_{j}(1-x_{j}) = 0$  |
| integrality, $x_{j}\in\mathbb{Z}$        | $\sin(\pi x_{j}) = 0$ |
> NLP can generalize [IP](/labyrinth/notes/math/co250/integer_programs)

### Concept
#### Nonlinear program
$$
\begin{gather*}
\begin{array}{rl}
\min && f(x) \\
\text{s.t. } && g_{i}(x) \leq 0 \quad (i=1,\dots, k)
\end{array} \tag{$P$} \\
\\
\begin{array}{rl}
\min && \lambda \\
\text{s.t. } && \lambda \geq f(x) \\
&& g_{i}(x) \leq 0 \quad (i=1,\dots, k)
\end{array} \tag{$Q$}
\end{gather*}
$$
> NLP can generalize [LP](/labyrinth/notes/math/co250/linear_programs)

TODO


Examples include Euclidean projection,
$$\min\{\|x-\bar x\|_2:x\in P\}$$
and sum-of-squares constructions whose value is zero exactly when a system holds. Generality does not imply tractability; these encodings transfer IP hardness to NLP.

### Application
TODO