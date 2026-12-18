---
tags:
  - co250/chapter2
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/simplex_algorithm
next: /labyrinth/notes/math/co250/feasible_regions

---
### Summary
Finding a basic feasible solution
```
given Ax = b
1. multiply the equations such that b>=0
2. construct an auxiliary problem, add m auxiliary variables
3. solve the auxiliary problem using the simplex algorithm
4. if w = 0, return the feasible solution to the original problem
5. else, return "infeasible"
```

Two-phase simplex
```mermaid
flowchart TD
    A["Convert LP to SEF"] --> B["Make b ≥ 0 by flipping constraint rows"]
    B --> C["Add artificial variables: Ax + a = b"]
    C --> D["Phase I: minimize w = Σaᵢ<br/>Start with a basic, x = 0"]
    D --> E["Make auxiliary objective canonical"]
    E --> F["Run simplex until Phase I is optimal"]
    F --> G{"Optimal w > 0?"}

    G -- Yes --> H["Original LP is infeasible"]
    G -- No: w = 0 --> I["Pivot zero artificial basics out;<br/>remove redundant rows if needed"]
    I --> J["Delete artificial columns"]
    J --> K["Phase II: restore original objective<br/>and make it canonical"]

    K --> L{"All reduced costs ≤ 0?"}
    L -- Yes --> M["Current BFS is optimal"]
    L -- No --> N["Choose entering j with reduced cost > 0"]
    N --> O{"Every entry of column Āⱼ ≤ 0?"}
    O -- Yes --> P["Original LP is unbounded;<br/>return feasible point and improving ray"]
    O -- No --> Q["Minimum ratio over Āᵢⱼ > 0;<br/>choose leaving variable and pivot"]
    Q --> L
```
### Concept
#### Finding a feasible solution
- the [simplex algorithm](/labyrinth/notes/math/co250/simplex_algorithm#Simplex_algorithm) finds the optimal solution given a feasible solution
- we first need to find a feasible solution

> [canonical form](/labyrinth/notes/math/co250/canonical_form) is insufficient, we might see a solution that is infeasible due to negative coefficients


Auxiliary problem
- add auxiliary variables to have a very obvious feasible solution
- try to reduce the auxiliary variables to 0

$$
\begin{gather*}
\begin{array}{ll}
\min & w = {\color{aqua} x_{n+1}} + {\color{aqua} \dots} + {\color{aqua} x_{n+m}} \\
\text{s.t.} \\
& \left(\begin{array}{c|c}A_{m\times n} & I_{m}\end{array}\right)x = b \\
& x \geq 0
\end{array} \\
\\
\begin{pmatrix}
x_{1} & \dots & x_{n} & {\color{aqua} x_{n+1}}  &  {\color{aqua} \dots}  &  {\color{aqua} x_{n+m}}
\end{pmatrix}^T \text{ is the optimal solution} \\
\\
\\
\begin{aligned}
w = 0 &\implies {\color{aqua} x_{n+1}} = {\color{aqua} \dots} = {\color{aqua} x_{n+m}} = 0\\
&\implies \begin{pmatrix}
x_{1} & \dots & x_{n}
\end{pmatrix}^T \text{ is a feasible solution to the original problem} \\
\\
\\
w > 0 &\implies \text{the original problem has no solutions}
\end{aligned}
\end{gather*}
$$
> we want to minimize the effect that the auxiliary variables have on the problem
> note: the auxiliary problem is not in [SEF](/labyrinth/notes/math/co250/standard_equality_form), we have to convert it to SEF and then to [canonical form](/labyrinth/notes/math/co250/canonical_form)

Auxilary SEF
$$
\min\left\{\mathbf{1}^Ta:Ax+Ia=b,\ x,a\ge0\right\} \longrightarrow \max\left\{-\mathbf{1}^Tx:Ax+Ia=b,x\ge0\right\}
$$

Non-zero auxiliary variables implies infeasibility
$$
\begin{align*}
&\text{Claim: }w>0 \implies \text{the original problem has no solution} \\
\\
&\text{Suppose not, that the original problem has solution }x_{1}', \dots, x_{n}' \\
\\
&\text{then, }\begin{aligned}[t]
&\begin{pmatrix}
x_{1}' & \dots & x_{n}' & 0 & \dots & 0
\end{pmatrix}^T\text{ is a feasible solution to the auxiliary problem} \\
\\
&\text{however, this solution would have objective value }0 \\
&\text{whilst the optimal solution, }w > 0
\end{aligned} \\
\\
&\text{ Contradiction} \\
\\
&\therefore w>0 \implies \text{the original problem has no solution}&\square
\end{align*}
$$




#### Two-phase simplex
- proves the [fundemental theorem of LP](/labyrinth/notes/math/co250/LP_outcomes#Fundamental_Theorem_of_LP)

```
Phase I: minimize sum of artificial variables
if z > 0:
	return infeasible
extract a feasible original basis
Phase II: restore original objective and run simplex
```

With Bland's rule, this proves an SEF LP is infeasible, unbounded, or has an optimal BFS. See [LP outcomes](/labyrinth/notes/math/co250/LP_outcomes).

### Application
Finding a feasible solution
$$
\begin{gather*}
\begin{pmatrix}
1 & 5 & 2 & 1 \\
2 & 9 & 0 & -3
\end{pmatrix}x = \begin{pmatrix}
7 \\
13
\end{pmatrix} \\
\\
\text{1) ensure RHS is non-negative} \\
\\
\text{done }b\geq 0 \\
\\
\\
\text{2) create an auxillary problem, with auxillary variables} \\
\\
\min w=x_5+x_6\quad\Longleftrightarrow\quad\max z=-w\\
\\
\begin{aligned}
z &= -x_{5}-x_{6} \\
&= (x_{1}+5x_{2}+2x_{3}+x_{4}-7) + (2x_{1}+9x_{2}-3x_{4}-13) \\
&= 3x_{1}+14x_{2}+2x_{3}-2x_{4}-20
\end{aligned} \\
\\
\text{Initial canonical tableau, }B=\{5,6\},\quad x\geq0:\\
\begin{array}{ccccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & x_6 & z & \text{RHS}\\ \hline
1 & 5 & 2 & 1 & 1 & 0 & 0 & 7\\
2 & 9 & 0 & -3 & 0 & 1 & 0 & 13\\ \hline
-3 & -14 & -2 & 2 & 0 & 0 & 1 & -20
\end{array}\\
\\
\text{feasible, solution: }x = \begin{pmatrix}
0 & 0 & 0 & 0 & 7 & 13
\end{pmatrix}^T \\
\\
\text{this problem is feasible and bounded, }\therefore\text{there must be an optimal solution} \\
\\
\\
\text{3) solve using simplex algorithm} \\
\\
\text{Choose }x_1\text{ to enter:}\quad
t=\min\left(\frac71,\frac{13}{2}\right)=\frac{13}{2},
\quad x_6\text{ leaves}\\
R_2\leftarrow\tfrac12R_2,\quad R_1\leftarrow R_1-R_2,\quad
R_z\leftarrow R_z+3R_2\\
\begin{array}{ccccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & x_6 & z & \text{RHS}\\ \hline
0 & \frac12 & 2 & \frac52 & 1 & -\frac12 & 0 & \frac12\\
1 & \frac92 & 0 & -\frac32 & 0 & \frac12 & 0 & \frac{13}{2}\\ \hline
0 & -\frac12 & -2 & -\frac52 & 0 & \frac32 & 1 & -\frac12
\end{array}\\
\\
\text{Choose }x_2\text{ to enter:}\quad
t=\min\left(\frac{1/2}{1/2},\frac{13/2}{9/2}\right)
=\min\left(1,\frac{13}{9}\right)=1,\quad x_5\text{ leaves}\\
R_1\leftarrow2R_1,\quad R_2\leftarrow R_2-\tfrac92R_1,\quad
R_z\leftarrow R_z+\tfrac12R_1\\
\begin{array}{ccccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & x_6 & z & \text{RHS}\\ \hline
0 & 1 & 4 & 5 & 2 & -1 & 0 & 1\\
1 & 0 & -18 & -24 & -9 & 5 & 0 & 2\\ \hline
0 & 0 & 0 & 0 & 1 & 1 & 1 & 0
\end{array}\\
z^*=0,\qquad w^*=-z^*=0\\
\\
\text{optimal solution: }x = \begin{pmatrix}
2 & 1 & 0 & 0 & 0 & 0
\end{pmatrix}^T \\
\\
\text{so }x = \begin{pmatrix}
2 & 1 & 0 & 0
\end{pmatrix}\text{ is a feasible solution to the original problem}
\end{gather*}
$$

Detect infeasibility
$$
\begin{gather*}
\begin{pmatrix}
5 & 1 & 1 \\
1 & -1 & -2
\end{pmatrix}x = \begin{pmatrix}
1 \\
-5
\end{pmatrix} \\
\\
\text{1) ensure RHS is non-negative} \\
\\
\begin{pmatrix}
5 & 1 & 1 \\
-1 & 1 & 2
\end{pmatrix}x = \begin{pmatrix}
1 \\
5
\end{pmatrix} \\
\\
\\
\text{2) create an auxillary problem, with auxillary variables} \\
\\
\min w=x_4+x_5\quad\Longleftrightarrow\quad\max z=-w\\
\text{Initial canonical tableau, }B=\{4,5\},\quad x\geq0:\\
\begin{array}{cccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & z & \text{RHS}\\ \hline
5 & 1 & 1 & 1 & 0 & 0 & 1\\
-1 & 1 & 2 & 0 & 1 & 0 & 5\\ \hline
-4 & -2 & -3 & 0 & 0 & 1 & -6
\end{array}\\
\\
\text{feasible, solution: }x = \begin{pmatrix}
0 & 0 & 0 & 1 & 5
\end{pmatrix}^T \\
\\
\text{this problem is feasible and bounded, }\therefore\text{there must be an optimal solution} \\
\\
\\
\text{3) solve using simplex algorithm} \\
\\
\text{Choose }x_3\text{ to enter:}\quad
t=\min\left(\frac11,\frac52\right)=1,\quad x_4\text{ leaves}\\
R_2\leftarrow R_2-2R_1,\qquad R_z\leftarrow R_z+3R_1\\
\begin{array}{cccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & z & \text{RHS}\\ \hline
5 & 1 & {\color{blue}1} & 1 & 0 & 0 & 1\\
-11 & -1 & 0 & -2 & 1 & 0 & 3\\ \hline
11 & 1 & 0 & 3 & 0 & 1 & -3
\end{array}\\
z^*=-3,\qquad w^*=-z^*=3>0\\
\\
\text{optimal solution: }x = \begin{pmatrix}
0 & 0 & 1 & 0 & 3
\end{pmatrix}^T \\
\\
\\
\text{4) prove that the original problem has no solutions} \\
\\
\begin{aligned}
&\text{Claim: the original problem has no solutions} \\
\\
&\text{Suppose not, that the original problem has solution }x_{1}', x_{2}',x_{3}' \\
\\
&\text{then, }\begin{aligned}[t]
&\begin{pmatrix}
x_{1}' & x_{2}' & x_{3}' & 0 & 0
\end{pmatrix}^T\text{ would be a feasible solution to the auxiliary problem} \\
\\
&\text{however, this solution would have objective value }0 \\
&\text{whilst the optimal auxiliary value is }w^* = 3
\end{aligned} \\
\\
&\therefore\text{ Contradiction}&\square
\end{aligned}
\end{gather*}
$$
