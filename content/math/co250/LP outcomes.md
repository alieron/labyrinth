---
tags:
  - co250/chapter2
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/nonlinear_programs
next: /labyrinth/notes/math/co250/standard_equality_form

---
### Summary
Outcomes

$$
P: \ \max\{c^Tx:Ax=b,x\ge0\}
$$

| Outcome       | Certificate                                                                    | Check                                            |
| ------------- | ------------------------------------------------------------------------------ | ------------------------------------------------ |
| Feasibility   | $\bar{x} \geq 0$                                                               | check $A\bar{x} = b$                             |
| Infeasibility | $y$ such that $y^TA > 0,\ y^Tb<0$                                              | means that $0\leq y^TAx = y^Tb<0$, contradiction |
| Unboundedness | $\bar{x}\geq0,\ d\geq0$ such that $A\bar{x}=b, \ Ad=0, \ c^Td>0$<br>           | means that $x(t) = \bar{x} + td,\ Ax(t) = b$     |
| Optimality    | $\bar{x}\geq 0, y$ such that $A\bar{x} = b, \ A^Ty\geq c, \ y^Tb = c^T\bar{x}$ |                                                  |
> for LP in [SEF](/labyrinth/notes/math/co250/standard_equality_form)

### Concept
#### Fundamental Theorem of LP
$$
\text{linear program}\begin{cases}
\text{has an optimal solution} \iff \text{is feasible} \\
\text{is infeasible} \\
\text{is unbounded}
\end{cases}
$$

Certificate
- proof of the outcome by the solver

#### Feasibility
- there is at least one feasible solution
- there is some assignment to the variables that satisfy all the constraints

$$
\exists \bar{x},\quad A \bar{x}=b,\ \bar{x}\ge0\iff P\text{ is feasible}
$$
#### Infeasibility
- no feasible solutions

Farkas' Lemma
- proving infeasibility
$$
\exists y, \quad y^TA \geq 0\text{ and }y^Tb <0 \iff P\text{ is infeasible}
$$
> will be slightly different for different forms of LP

$$
\begin{align*}
&\text{Claim: }\exists y, \quad y^TA \geq 0\land y^Tb <0 \iff P\text{ is infeasible}\\
\\
& (\implies) \ \text{Suppose }\exists y \\
& \quad\begin{aligned}
&\text{then for feasible }x, \ Ax = b \\
& y^TAx=y^Tb \\
\\
& y^TA \geq 0\land y^Tb <0 \\
\\
&\therefore 0\le y^TAx=y^Tb<0 \\
&\therefore P\text{ is infeasible}
\end{aligned}
\\
\\
& (\impliedby) \ \text{requires Strong Duality} \\
&&\square
\end{align*}
$$
> the proof of the converse requires strong duality

#### Unbounded
- max/min LP is unbounded if there is a feasible solution greater/smaller than all feasible solutions
- "there's always a bigger fish"

$$
P\text{ is unbounded} \iff \exists x(t), \quad t\to \infty \implies x(t) \to \infty
$$

Proving unboundedness
- construct a family of feasible solutions $x(t)$ and show that as $t$ increases, the function goes to infinity

$$
\exists \bar{x},d \geq 0, \quad A\bar{x}=b \land Ad=0\land c^Td>0 \iff P\text{ is unbounded}
$$

$$
\begin{align*}
&\text{Claim: }\exists \bar{x},d \geq 0, \quad A\bar{x}=b \land Ad=0\land c^Td>0 \iff P\text{ is unbounded} \\
\\
&(\implies)\ \text{Let }x(t) = \bar{x}+td, \ t \geq 0 \\
\\
&\quad \begin{aligned}
& x(t) \geq 0 \\
& Ax(t) = A(\bar{x} + td) = \underbrace{ A\bar{x} }_{ b } + t\underbrace{ Ad }_{ 0 } = b \\
\\
& c^Tx(t) = c^T(\bar{x}+td) = c^T\bar{x}+t\underbrace{ c^Td }_{ >0 } \to +\infty
\end{aligned} \\
\\
& \quad \therefore P\text{ is unbounded} \\
\\
&(\impliedby) \ \text{TODO}
\end{align*}
$$

TODO converse
![[Pasted image 20261214173434.png]]
![[Pasted image 20261214173452.png]]

#### Optimality
- max/min problem => optimal solution is a feasible solution that max/min the objective
- only possible if the LP is feasible


Proving optimality
$$
\exists \bar{x}\geq0, y, \quad A\bar{x}=b\land y^TA \geq c^T\land y^Tb = c^T\bar{x} \iff \bar{x}\text{ is optimal for }P
$$
> the proof requires [strong duality](/labyrinth/notes/math/co250/strong_duality)

### Application
Feasibility
$$
\begin{gather*}
\begin{array}{rl}
\max &  x_{1}-x_{2} \\
\text{such that} & 4x_{1} +x_{2}\geq 2 \\
 & 2x_{1}-3x_{2}\leq 4 \\
 & x_{1},x_{2}\geq 0
\end{array} \\
\\
\begin{array}{lc}
\begin{aligned}
x_{1}&=1 \\
x_{2}&=3
\end{aligned} & \text{feasible} \\
\\
\begin{aligned}
x_{1}&=3 \\
x_{2}&=0
\end{aligned} & \text{infeasible}
\end{array}
\end{gather*}
$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick,scale=0.9]
\draw[->] (-0.4,0) -- (5,0) node[right] {$x_1$};
\draw[->] (0,-0.4) -- (0,4.5) node[above] {$x_2$};
\draw[cyan] (0,2) -- (0.5,0) -- (2,0) -- (5,2);
\draw[gray,dashed] (2,0) -- (5,2);
\draw[gray,dashed] (0,2) -- (0.5,0);
\draw[->,cyan] (0,2) -- (0,4);
\draw[->,cyan] (3,0.667) -- (4.7,1.8);
\node[cyan] at (2.4,3.7) {feasible region (above both lines)};
\node[below] at (0.5,0) {$\frac12$};
\node[below] at (2,0) {$2$};
\node[left] at (0,2) {$2$};
\node[gray,rotate=-76] at (0.65,1.4) {$4x_1+x_2=2$};
\node[gray,rotate=34] at (3.8,0.6) {$2x_1-3x_2=4$};
\draw[green] (1,3) circle (2pt) node[right] {$(1,3)$ feasible};
\draw[red] (2.92,-0.08) -- (3.08,0.08);
\draw[red] (2.92,0.08) -- (3.08,-0.08);
\node[red,below] at (3,0) {$(3,0)$ infeasible};
\end{tikzpicture}
\end{document}
```


Optimality
- infinite optimal solutions

$$
\begin{gather*}
\begin{array}{rl}
\max &  x_{1} \\
\text{such that} & x_{1}\leq 1 \\
 & x_{2} \geq 1
\end{array} \\
\\
\begin{array}{lc}
\begin{aligned}
x_{1}&=1 \\
x_{2}&=\alpha, \quad \alpha\geq1
\end{aligned} & \text{feasible and optimal}
\end{array}
\end{gather*}
$$
> there can be multiple optimal solutions

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick]
\draw[->] (-2.5,0) -- (2,0) node[right] {$x_1$};
\draw[->] (0,-0.4) -- (0,4) node[above] {$x_2$};
\draw[cyan,->] (1,1) -- (-2.3,1);
\draw[green,very thick,->] (1,1) -- (1,3.7);
\node[below] at (1,0) {$1$};
\node[left] at (0,1) {$1$};
\node[cyan,align=center] at (-1,2.6) {feasible\\$x_1\leq1,\ x_2\geq1$};
\node[green,right,align=left] at (1,2.6) {optimal ray\\$(1,\alpha),\ \alpha\geq1$};
\end{tikzpicture}
\end{document}
```

Cyan and green bound the feasible region, which extends left and upward; no nonnegativity constraints are assumed beyond those stated.

- feasible but no optimal, unbounded

$$
\begin{gather*}
\begin{array}{rl}
\max &  x_{1} \\
\text{such that} & x_{1}\geq 1 \\
\end{array} \\
\\
\begin{array}{lc}
\begin{aligned}
x_{1}&=1 
\end{aligned} & \text{feasible but not optimal}
\end{array}
\end{gather*}
$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick]
\draw[->] (-0.6,0) -- (5,0) node[right] {$x_1$};
\draw[->] (0,-0.7) -- (0,1.8) node[above] {$u$};
\draw[cyan,very thick,->] (1,0) -- (4.7,0);
\draw[cyan] (1,-0.12) -- (1,0.12);
\node[below] at (1,-0.12) {$1$};
\node[cyan,above] at (2.8,0.3) {feasible: $x_1\geq1$};
\draw[green,->] (2,1.1) -- (4.3,1.1) node[midway,above] {objective increases};
\end{tikzpicture}
\end{document}
```

The auxiliary coordinate $u=0$ embeds this one-variable feasible ray in two axes; it is not an additional decision variable.

Strict inequalities
$$
\begin{gather*}
\begin{array}{rl}
\max &  x \\
\text{such that} & x< 1 \\
\end{array} \\
\\
\begin{array}{rl}
\text{feasible} & x=0 \\
\text{not unbounded} & 1\text{ is the upper bound} \\
\text{no optimal} & 
\end{array}
\end{gather*}
$$

$$
\begin{align*}
& \text{Claim: } x\text{ has no optimal solution} \\
\\
& \text{Suppose not, that } x\text{ is an optimal solution}\\
\\
&\text{Let }x' = \frac{x+1}{2}\\
\\
&\text{so }\\
&\quad\begin{aligned}[t]
& x' < 1\text{ is feasible and }x' > x \\
\end{aligned}\\
\\
&\therefore x\text{ is not optimal}\\
\\
&\text{Contradiction} \\
&&\square
\end{align*}
$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick]
\draw[->] (-3,0) -- (2.5,0) node[right] {$x$};
\draw[->] (0,-0.7) -- (0,1.8) node[above] {$u$};
\draw[cyan,very thick,->] (0.92,0) -- (-2.7,0);
\draw[cyan] (1,0) circle (2.5pt);
\node[below] at (1,-0.12) {$1$};
\node[cyan,above] at (-1.3,0.3) {feasible: $x<1$};
\draw[green,->] (-1.6,1.1) -- (0.9,1.1) node[midway,above] {$x\to1^{-}$};
\end{tikzpicture}
\end{document}
```

Here $u=0$ is auxiliary. The open endpoint excludes $x=1$, so the supremum is not attained.

Nonlinear objective function
$$
\begin{gather*}
\begin{array}{rl}
\min &  \frac{1}{x} \\
\text{such that} & x\geq 1 \\
\end{array} \\
\\
\begin{array}{rl}
\text{feasible} & x=1 \\
\text{not unbounded} & 1\text{ is the upper bound} \\
\text{no optimal} & 
\end{array}
\end{gather*}
$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick]
\draw[->] (-0.6,0) -- (5,0) node[right] {$x$};
\draw[->] (0,-0.7) -- (0,1.8) node[above] {$u$};
\draw[cyan,very thick,->] (1,0) -- (4.7,0);
\draw[cyan] (1,-0.12) -- (1,0.12);
\node[below] at (1,-0.12) {$1$};
\node[cyan,above] at (2.8,0.3) {feasible: $x\geq1$};
\draw[green,->] (2,1.1) -- (4.3,1.1) node[midway,above] {$1/x\to0$};
\end{tikzpicture}
\end{document}
```

Here $u=0$ is auxiliary. Along the feasible ray, the objective approaches its infimum $0$ but never attains it.

#### Practice: infeasibility from row combinations

For
$$
A=\begin{pmatrix}
3&-2&-6&7\\
2&-1&-2&4
\end{pmatrix},
\qquad
b=\begin{pmatrix}6\\2\end{pmatrix},
$$
show that $Ax=b,\ x\geq0$ is infeasible by finding a row combination whose left-hand coefficients are nonnegative and whose right-hand side is negative.

> [!solution]- Check
> Choose $y=(-1,2)^T$. Then
> $$
> y^TA=(1,0,2,1)\geq0,\qquad y^Tb=-2<0.
> $$
> Any feasible $x$ would therefore satisfy $0\leq x_1+2x_3+x_4=-2$, a contradiction.

For an equivalent two-axis description, eliminate $x_2,x_4$:
$$
x_4=-2-x_1-2x_3,\qquad x_2=-10-2x_1-10x_3.
$$
Thus the projected feasible region would require
$$
x_1,x_3\geq0,\qquad x_1+2x_3\leq-2,\qquad x_1+5x_3\leq-5.
$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick,scale=0.85]
\draw[->] (-5.8,0) -- (3,0) node[right] {$x_1$};
\draw[->] (0,-2) -- (0,3) node[above] {$x_3$};
\draw[cyan,very thick,->] (0,0) -- (2.7,0);
\draw[cyan,very thick,->] (0,0) -- (0,2.7);
\node[cyan,align=center] at (1.5,1.5) {$x_1,x_3\geq0$};
\draw[red] (-5,1.5) -- (1,-1.5);
\draw[red,dashed] (-5.5,0.1) -- (2.5,-1.5);
\node[red,rotate=-27,above] at (-3.4,0.7) {$x_1+2x_3=-2$};
\node[red,rotate=-11,below] at (-3.4,-0.32) {$x_1+5x_3=-5$};
\draw[red,->] (-3,0.5) -- (-3,-0.3);
\draw[red,->] (-4,-0.2) -- (-4,-1);
\node[below] at (-2,0) {$-2$};
\node[below] at (-5,0) {$-5$};
\node[right] at (0,-1) {$-1$};
\node[align=center] at (-3.6,2.3) {feasible region is empty};
\end{tikzpicture}
\end{document}
```

Cyan marks the nonnegative quadrant; red arrows indicate the required sides below the two constraint lines. There is no common intersection.

#### Practice: unboundedness as a family of points

Consider
$$
\max\{c^Tx:Ax=b,\ x\geq0\},
\qquad
A=\begin{pmatrix}
-1&-1&1&0\\
-2&1&0&1
\end{pmatrix},
\quad
b=\begin{pmatrix}2\\1\end{pmatrix},
\quad
c=\begin{pmatrix}-1\\0\\0\\1\end{pmatrix}.
$$
Find a feasible point $\bar x$ and a direction $d$ such that $x(t)=\bar x+td$ is feasible for every $t\geq0$ and $c^Tx(t)\to\infty$.

> [!solution]- Check
> Take $\bar x=(0,0,2,1)^T$ and $d=(1,0,1,2)^T$. Then
> $$
> A\bar x=b,\qquad Ad=0,\qquad \bar x,d\geq0,\qquad c^Td=1.
> $$
> Hence $x(t)=(t,0,2+t,1+2t)^T$ is feasible for $t\geq0$, and $c^Tx(t)=1+t\to\infty$.

Eliminating $x_3,x_4$ gives
$$
x_3=2+x_1+x_2,\qquad x_4=1+2x_1-x_2.
$$
The equivalent two-axis feasible region is $x_1\geq0,\ 0\leq x_2\leq1+2x_1$, and the objective becomes $1+x_1-x_2$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick,scale=0.9]
\draw[->] (-0.5,0) -- (4.5,0) node[right] {$x_1$};
\draw[->] (0,-0.6) -- (0,5) node[above] {$x_2$};
\draw[cyan] (0,0) -- (0,1);
\draw[cyan,->] (0,1) -- (1.8,4.6);
\draw[green,very thick,->] (0,0) -- (4.2,0);
\node[left] at (0,1) {$1$};
\node[cyan,rotate=63,above] at (1,3) {$x_2=1+2x_1$};
\node[cyan,align=center] at (2.8,2.2) {feasible\\$0\leq x_2\leq1+2x_1$};
\node[green,below,align=center] at (2.5,-0.2) {improving ray: $(x_1,x_2)=(t,0)$\\$c^Tx(t)=1+t\to\infty$};
\end{tikzpicture}
\end{document}
```

Cyan and green trace the feasible boundary; the region extends to the right. The green ray lifts to the four-variable family above.

