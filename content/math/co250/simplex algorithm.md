---
tags:
  - co250/chapter2
  - math/optimization
complete: false
prev: /labyrinth/notes/math/co250/canonical_form
next: /labyrinth/notes/math/co250/two-phase_simplex

---
### Summary
Simplex algorithm
TODO




### Concept
#### Simplex algorithm
- finds the optimal solution given a **basic feasible solution(BFS)**
- pick non-basic variable with objective entry >0, increase that variable

```
repeat
  if every reduced cost c̄_j ≤ 0:
	  return current BFS (optimal)
	  
  choose entering j with c̄_j > 0
  
  if all entries in Ā_j ≤ 0:
	  return unbounded
	  
  t <- min { b̄_i/Ā_ij : Ā_ij > 0 }
  choose a minimizing basic index to leave
  pivot
```

- canonical form is useful
$$
\max\left\{\bar{c}^{T}x+\bar{z}:\bar{A}x=\bar{b}, \ x\geq 0 \right\} \longrightarrow \max\left\{\bar{c}_{N}^{T}x_{N}+\bar{z}:x_{B} + \bar{A}_{N}x_{N} = \bar{b}, \ x\geq 0 \right\} \\
\\
\text{objective is a function of non-basic vars:}\\
\begin{aligned}
z&= \bar{c}^{T}x+\bar{z} \\
&= \underbrace{ \bar{c}_{B}^{T} }_{ 0^T }x_{B}+\bar{c}_{N}^Tx_{N}+\bar{z} \\
&= \bar{c}_{N}^Tx_{N}+\bar{z} \\
\end{aligned} \\
\\
\begin{aligned}
Ax &= b \\
A_{B}^{-1}Ax &= A_{B}^{-1}b \\
A_{B}^{-1}(A_{B}x_{B}+A_{N}x_{N}) &= A_{B}^{-1}b \\
x_{B} + A_{B}^{-1}A_{N}x_{N} &= A_{B}^{-1}b \\
x_{B} + \bar{A}_{N}x_{N} &= \bar{b}
\end{aligned}
$$



$$
\begin{gather*}
\text{for some }j\not\in B, \ x_{j} = t \geq0 \\
\text{keep the rest of the non-basic variables }x_{k}= 0
\\
x_{B} = b - tA_{j} \\
\\
\text{choose large }t\text{ such that }x_{B}\geq0
\end{gather*}
$$


Bland's rule
- prevent cycling in the simplex algorithm
- ensures termination
- choose the smallest element to enter and leave the basis

#### Simplex tableau
- comes from the [row reduction of canonical form](/labyrinth/notes/math/co250/canonical_form#^8cada7)

$$
\begin{gather*}
\text{Initial tableau, }B=\{1,4\}:\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
1 & 1 & 2 & 0 & 0 & 2\\
0 & 1 & 1 & 1 & 0 & 5\\ \hline
0 & -1 & -3 & 0 & 1 & 0
\end{array} \\
\\
\text{initial feasible solution: }x = \begin{pmatrix}
2 & 0 & 0 & 5
\end{pmatrix}^T
\end{gather*}
$$
$$
\begin{gather*}
\text{1) choose }x_2\text{ to enter, keeping }x_3=0:\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
1 & {\color{red}1} & 2 & 0 & 0 & 2\\
0 & {\color{red}1} & 1 & 1 & 0 & 5\\ \hline
0 & {\color{red}-1} & -3 & 0 & 1 & 0
\end{array}
\end{gather*}
$$
$$
\begin{gather*}
\text{2) choose the largest }t\text{ such that }x_{B} \geq 0 \\
\\
t = \min\left( \frac{2}{1}, \frac{5}{1} \right) = 2 \\
\\
\text{new feasible solution: }x=\begin{pmatrix}
0 & 2 & 0 & 3
\end{pmatrix}^T, \quad B' = \{ 2,4 \}
\end{gather*}
$$
> note that the new feasible solutions are all basic feasible solutions

$$
\begin{gather*}
\text{3) pivot: }x_2\text{ enters, }x_1\text{ leaves}\\
R_2\leftarrow R_2-R_1,\qquad R_z\leftarrow R_z+R_1\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
1 & {\color{blue}1} & 2 & 0 & 0 & 2\\
-1 & 0 & -1 & 1 & 0 & 3\\ \hline
1 & 0 & -1 & 0 & 1 & 2
\end{array}
\end{gather*}
$$
$$
\begin{gather*}
\text{4) choose }x_3\text{ to enter:}\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
1 & 1 & {\color{red}2} & 0 & 0 & 2\\
-1 & 0 & {\color{red}-1} & 1 & 0 & 3\\ \hline
1 & 0 & {\color{red}-1} & 0 & 1 & 2
\end{array}
\end{gather*}
$$
$$
\begin{gather*}
\text{5) choose the largest }t\text{ such that }x_{B'} \geq 0 \\
\\
t = \min\left( \frac{2}{2}, - \right) = 1 \\
\\
\text{new feasible solution: }\begin{pmatrix}
0 & 0 & 1 & 4
\end{pmatrix}^T, \quad B'' = \{ 3,4 \}
\end{gather*}
$$
> the -1 term does not restict $t$, since any value of $t$ will gaurentee $x_{4}\geq 0$

$$
\begin{gather*}
\text{6) pivot: }x_3\text{ enters, }x_2\text{ leaves}\\
R_1\leftarrow\tfrac12R_1,\qquad
R_2\leftarrow R_2+R_1,\qquad R_z\leftarrow R_z+R_1\\
\begin{array}{ccccc|c}
x_1 & x_2 & x_3 & x_4 & z & \text{RHS}\\ \hline
\frac12 & \frac12 & {\color{blue}1} & 0 & 0 & 1\\
-\frac12 & \frac12 & 0 & 1 & 0 & 4\\ \hline
\frac32 & \frac12 & 0 & 0 & 1 & 3
\end{array}
\end{gather*}
$$
> stop the algorithm, since there are no more non-basic variables with 

$$
\begin{gather*}
\text{7) prove that this solution is optimal}\\
\\
\underbrace{(-1.5,\;-0.5,\;0,\;0)}_{\leq{\class{bold}{0}}}\underbrace{x}_{\geq \class{bold}{0}}+3 \leq 3 \\
\text{with }\begin{pmatrix}
0 & 0 & 1 & 4
\end{pmatrix}^T, \ z = 3 \quad\therefore \text{optimal}
\end{gather*}
$$

### Application
Unbounded LP
$$
\begin{gather*}
\text{Initial tableau, }B=\{1,4,5\}:\\
\begin{array}{cccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & z & \text{RHS}\\ \hline
1 & -2 & {\color{red}1} & 0 & 0 & 0 & 1\\
0 & 5 & {\color{red}-3} & 1 & 0 & 0 & 1\\
0 & 4 & {\color{red}-2} & 0 & 1 & 0 & 2\\ \hline
0 & 4 & {\color{red}-3} & 0 & 0 & 1 & 0
\end{array}\\
\\
t=\min\left(\frac11,-,-\right)=1\\
\\
\Downarrow \ x_{3}\text{ enters, }x_{1}\text{ leaves} \\
\\
R_2\leftarrow R_2+3R_1,\quad R_3\leftarrow R_3+2R_1,\quad
R_z\leftarrow R_z+3R_1\\
\begin{array}{cccccc|c}
x_1 & x_2 & x_3 & x_4 & x_5 & z & \text{RHS}\\ \hline
1 & -2 & {\color{blue}1} & 0 & 0 & 0 & 1\\
3 & -1 & 0 & 1 & 0 & 0 & 4\\
2 & 0 & 0 & 0 & 1 & 0 & 4\\ \hline
3 & -2 & 0 & 0 & 0 & 1 & 3
\end{array}\\
\\
\Downarrow\text{ trying with } x_{2}\\
\\
\begin{pmatrix}
x_{3} \\
x_{4} \\
x_{5}
\end{pmatrix} = \begin{pmatrix}
1 \\
4 \\
4
\end{pmatrix} - t \begin{pmatrix}
-2 \\
-1 \\
0
\end{pmatrix} \\
\\
t = \min(-,-,-):\quad\text{no positive pivot-column entries, hence no finite bound}\\
\\
\\
\begin{aligned}
x_{2} &= t \\
x_{1} &= 0 & \text{(non-basic variable)} \\
\begin{pmatrix}
x_{3} \\
x_{4} \\
x_{5}
\end{pmatrix} &= \begin{pmatrix}
1 \\
4 \\
4
\end{pmatrix} - t \begin{pmatrix}
-2 \\
-1 \\
0
\end{pmatrix}
\end{aligned} \\
\\
x(t) = \begin{pmatrix}
0 \\
t \\
1+2t \\
4+t \\
4
\end{pmatrix} = \underbrace{ \begin{pmatrix}
0 \\
0 \\
1 \\
4 \\
4
\end{pmatrix} }_{ \bar{x} } + t \underbrace{ \begin{pmatrix}
0 \\
1 \\
2 \\
1 \\
0
\end{pmatrix} }_{ r } \\
\\
\forall t\geq 0, \ x(t)\text{ is feasible} \\
t \to \infty \implies z = 3+2t \to \infty 
\end{gather*}
$$
> $\bar{x}$ and $r$ can be considered the certificate for the LP's [unboundedness](/labyrinth/notes/math/co250/LP_outcomes#Unbounded)
> notice, if the column of the chosen non-basic solution is <=0, then the LP is unbounded

Simplex tableau
$$
\begin{gather*}
\begin{array}{rl}
\text{max} & z = 30x_{1}+40x_{2} \\
\text{s.t.} &  \\
& 2x_{1}+x_{2} \leq 10 \\
 & x_{1}+x_{2}\leq 7 \\
 & x_{1}+2x_{2} \leq 12 \\
 & x_{1},x_{2}\geq 0
\end{array} \\
\\
\begin{aligned}
& z -30x_{1} - 40x_{2} = 0 \\
& 2x_{1}+ x_{2} +s_{1} = 10 \\
& x_{1}+x_{2} +s_{2} = 7 \\
& x_{1}+2x_{2} + s_{3} = 12
\end{aligned}\\
\\
\\
\text{1. initial tableau:} \\
\\
\begin{array}{cccccc|c}
x_{1} & x_{2} & s_{1} & s_{2} & s_{3} & z & \text{RHS} \\ 
\hline
2 & 1 & 1 & 0 & 0 & 0 & 10 \\
1 & 1 & 0 & 1 & 0 & 0 & 7 \\
1 & 2 & 0 & 0 & 1 & 0 & 12 \\
\hline
-30 & -40 & 0 & 0 & 0 & 1 & 0
\end{array} \\
\\
\\
\text{2. first iteration, smallest value in z row} \\
\\
\begin{array}{cccccc|c}
x_{1} & x_{2} & s_{1} & s_{2} & s_{3} & z & \text{RHS} \\ 
\hline
2 & {\color{red} 1} & 1 & 0 & 0 & 0 & 10 \\
1 & {\color{red} 1} & 0 & 1 & 0 & 0 & 7 \\
1 & {\color{red} 2} & 0 & 0 & 1 & 0 & 12 \\
\hline
-30 & {\color{red} -40} & 0 & 0 & 0 & 1 & 0
\end{array} \\
\\
\min\left( \frac{10}{1}, \frac{7}{1}, \frac{12}{2} \right) = 6 \\
\\
\\
\text{3. make that column a pivot column} \\
\\
\begin{array}{cccccc|c}
x_{1} & x_{2} & s_{1} & s_{2} & s_{3} & z & \text{RHS} \\ 
\hline
\frac{3}{2} & 0 & 1 & 0 & - \frac{1}{2} & 0 & 4 \\
\frac{1}{2} & 0 & 0 & 1 & -\frac{1}{2} & 0 & 1 \\
\frac{1}{2} & {\color{blue} 1} & 0 & 0 & \frac{1}{2} & 0 & 6 \\
\hline
-10 & 0 & 0 & 0 & 20 & 1 & 240
\end{array} \\
\end{gather*}
$$


### Extra
Octave function to solve an LP using two-phase simplex
```octave
function [x, z, B, status] = simplex_lp(c, A, b)
  % Solve:
  %   maximize c' * x
  %   subject to A*x = b, x >= 0
  %
  % status: "optimal", "infeasible", or "unbounded"
  %
  % Uses two-phase primal simplex with Bland's pivot rule.
  % Intended for small classroom problems.

  tol = 1e-9;
  maxiter = 10000;

  c = c(:);
  b = b(:);
  [m, n] = size(A);

  if length(c) != n || length(b) != m
    error("Dimensions of c, A, and b do not match.");
  endif

  if any(!isfinite(A(:))) || any(!isfinite(b)) ...
      || any(!isfinite(c))
    error("Inputs must contain only finite numbers.");
  endif

  x = [];
  z = NaN;
  B = [];

  % Make every RHS nonnegative.
  neg = (b < 0);
  A(neg, :) = -A(neg, :);
  b(neg) = -b(neg);

  % Phase I:
  % Add artificial variables a >= 0:
  %   A*x + I*a = b
  % Maximize -sum(a), initially using a as the basis.
  Awork = [A, eye(m)];
  cphase1 = [zeros(n, 1); -ones(m, 1)];
  B = n + (1:m);

  [B, phase_status] = simplex_pivots( ...
      cphase1, Awork, b, B, tol, maxiter);

  if !strcmp(phase_status, "optimal")
    error("Numerical failure during Phase I.");
  endif

  [Ac, bc, ~, phase_value] = ...
      canonical_lp(cphase1, Awork, b, B);

  if phase_value < -tol
    status = "infeasible";
    B = [];
    return;
  endif

  % Remove any zero-valued artificial variables still basic.
  % Pivot in an original variable when possible.
  % Otherwise, the transformed row is redundant.
  while any(B > n)
    [Ac, bc] = canonical_lp(cphase1, Awork, b, B);
    r = find(B > n, 1);

    if abs(bc(r)) > tol
      error("Numerical failure removing artificial variables.");
    endif

    nonbasic = setdiff(1:n, B);
    candidates = nonbasic(abs(Ac(r, nonbasic)) > tol);

    if !isempty(candidates)
      B(r) = candidates(1);
    else
      % Work with the equivalent canonical equations.
      Awork = Ac;
      b = bc;
      Awork(r, :) = [];
      b(r) = [];
      B(r) = [];
    endif
  endwhile

  % Delete all artificial-variable columns.
  Awork = Awork(:, 1:n);

  % Phase II: optimize the original objective.
  [B, status] = simplex_pivots( ...
      c, Awork, b, B, tol, maxiter);

  [~, bc] = canonical_lp(c, Awork, b, B);
  bc(abs(bc) < tol) = 0;

  x = zeros(n, 1);
  x(B) = bc;

  if strcmp(status, "unbounded")
    z = Inf;
  else
    z = c' * x;
  endif
endfunction


function [B, status] = simplex_pivots(c, A, b, B, tol, maxiter)
  % Primal simplex from a feasible basis.

  n = columns(A);

  for iteration = 1:maxiter
    [Ac, bc, cc] = canonical_lp(c, A, b, B);

    if any(bc < -tol)
      error("The current basis is not feasible.");
    endif

    bc(abs(bc) < tol) = 0;

    % Bland's rule: smallest-index improving variable enters.
    nonbasic = setdiff(1:n, B);
    improving = nonbasic(cc(nonbasic) > tol);

    if isempty(improving)
      status = "optimal";
      return;
    endif

    entering = improving(1);
    d = Ac(:, entering);

    % x_B = bc - d*t, so only d_i > 0 limits t.
    eligible = find(d > tol);

    if isempty(eligible)
      status = "unbounded";
      return;
    endif

    ratios = bc(eligible) ./ d(eligible);
    theta = min(ratios);

    % Break minimum-ratio ties using basic-variable indices.
    tied = eligible(abs(ratios - theta) <= tol);
    [~, k] = min(B(tied));
    leaving_row = tied(k);

    B(leaving_row) = entering;
  endfor

  error("Iteration limit reached.");
endfunction
```
