---
prev: "[3SAT](/labyrinth/notes/cs/cs341/3SAT)"
tags: []
complete: false
next: /labyrinth/notes/cs/cs341/NP-completeness

---
### Concept
#### Polynomial-time
- set of decision problems that can be solved by algorithms with time complexity $O(n^c)$ with constant $c$

#### Non-deterministic Polynomial-time
- set of decision problems that can be verified in polynomial time
- there is a poly time algorithm V for every instance I, where there is a polynomial-length witness w for which V accepts (I,w) iff I is a yes-instance

#### All problems in P are in NP
$$
\begin{align*}
&\text{Claim: }P\subseteq NP \\
\\

\end{align*}
$$let A in P
design V to ignore the witness
V computes directly, whether I is a yes-instance, this can be done in poly-time