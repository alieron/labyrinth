---
tags:
  - co250/chapter4
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/weak_duality
next: /labyrinth/notes/math/co250/complementary_slackness

---
### Summary
Outcome table

| Primal\dual | has optimal  | unbounded | infeasible |
| ----------- | ------------ | --------- | ---------- |
| has optimum | equal values | X         | X          |
| unbounded   | X            | X         | possible   |
| infeasible  | X            | possible  | possible   |

### Concept
#### Strong duality
- for feasible primal-dual pair, equality of primal-dual objective value implies optimality

$$
\begin{align*}
&\text{Claim: }\hat{x}\text{ is optimal for }P\land \hat{y}\text{ is optimal for }D \iff c^T\hat{x} = b^T\hat{y}
\end{align*}
$$

TODO: improve

$$
\begin{align*}
&\text{Claim: }P\text{ has optimal} \implies D\text{ has optimal}\land c^Tx = b^Ty \\
\\
&\text{Suppose }P\text{ has an optimal for basis }B \\
&\quad\text{then }z = \bar{z} + \bar{c}_{N}^Tx_{N}, \ \bar{c}_{N}\leq 0\text{ after simplex} \\
\\
&\quad\begin{aligned}
&\text{Let }\hat{x}\text{ be a basic feasible solution of }P\text{ and }\hat{y} = (A_{B}^T)^{-1}c_{B} \\
\\
&\quad \begin{aligned}
\bar c^T&=c^T-c_B^TA_B^{-1}A, \ \bar{c}^T \leq 0 \\
&=c^T-\hat y^TA \leq 0
\end{aligned} \\
\\
&\quad c^T \leq \hat{y}^TA \\
&\quad A^T \hat{y} \geq c \\
\\
&\therefore \hat{y}\text{ is feasible for }D \\
\\
\\
&\quad \hat{x}_{B} = A_{B}^{-1} b, \ \hat{x}_{N} = 0 \\
\\
&\quad\begin{aligned}
c^T\hat{x} &= c_{B}^T\hat{x}_{B} + c_{N}^T\hat{x}_{B} \\
&= c_{B}^T\hat{x}_{B} \\
&= c_{B}^TA_{B}^{-1} b \\
&= \hat{y}^Tb \\
&= b^T\hat{y} \\
\end{aligned} \\
\\
&\therefore c^T\hat x=b^T\hat y \\
\\
\\
&\quad c^Tx \leq b^T\hat{y} = c^T\hat{x} \leq b^Ty \\
\\
&\quad c^Tx \leq c^T\hat{x}, \ \hat{x}\text{ has the largest objective value out of all feasible }x \\
&\quad b^Ty \geq b^T\hat{y}, \ \hat{y}\text{ has the smallest objective value out of all feasible }y \\
\\
&\therefore \hat{x}\text{ is primal optimal/maximum} \\
&\therefore \hat{y}\text{ is dual optimal/minimum}
\end{aligned}
\end{align*}
$$


### Application
Proof of [infeasibility certificate](/labyrinth/notes/math/co250/LP_outcomes#Infeasibility)
![[temp4.png]]
![[temp5.png]]
![[temp6.png]]

Proof of [optimality certificate](/labyrinth/notes/math/co250/LP_outcomes#Optimality)
![[temp7.png]]
![[temp8.png]]