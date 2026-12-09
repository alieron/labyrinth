---
tags:
  - cs341
  - cs/graph_algorithms
complete: false
---
### Summary
Cycle detection algorithms

|                                                                    | Description                              | Time Complexity |
| ------------------------------------------------------------------ | ---------------------------------------- | --------------- |
| [tortoise-and-hare](/labyrinth/notes/cs/cs341/cycle_detection#Tortoise-and-Hare_Algorithm) | slow and fast pointers                   | $O(n)$          |
| [DFS cycle detection](/labyrinth/notes/cs/cs2040s/DFS#^ba4cca)                               | vertex is explored but not fully visited | $O(n)$          |


### Concept
#### Tortoise-and-Hare Algorithm
- cycle detection in a sequence/graph
- two pointers

Phase 1: cycle detection
- check if the tail leads to a cycle eventually
- tortoise(slow) jumps once, hare(fast) jumps twice

```
HasCycle(s): 
	slow = s
	fast = s
	
	while fast is not null and fast.next is not null:
		slow = slow.next // Move 1 step
		fast = fast.next.next // Move 2 steps 
		
		if slow == fast:
			return true // Cycle detected
		
		return false // Reached end of list, no cycle
```

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex,on grid]
\node[vertex] (v3) at (0,0) {$3$};
\node[vertex,left=2 of v3] (v2) {$2$};
\node[vertex,left=2 of v2] (v1) {$1$};
\node[vertex,left=2 of v1,label=above:{$s$}] (v0) {$0$};
\node[vertex,above right=2.28cm and 1.66cm of v3] (v4) {$4$};
\node[vertex,purple,below right=.87cm and 2.68cm of v4,very thick,label=right:{$S=F$}] (v5) {$5$};
\node[vertex,below=2.82cm of v5] (v6) {$6$};
\node[vertex,below right=2.28cm and 1.66cm of v3] (v7) {$7$};
\foreach \a/\b in {v0/v1,v1/v2,v2/v3,v3/v4,v4/v5,v5/v6,v6/v7,v7/v3} {
  \draw[->] (\a)--(\b);
}
\draw[->,green,very thick] (v0) to[bend left=40] node[above] {$S_1$} (v1);
\draw[->,green,very thick] (v1) to[bend left=40] node[above] {$S_2$} (v2);
\draw[->,green,very thick] (v2) to[bend left=40] node[above] {$S_3$} (v3);
\draw[->,green,very thick] (v3) to[bend left=40] node[left] {$S_4$} (v4);
\draw[->,green,very thick] (v4) to[bend left=40] node[above] {$S_5$} (v5);
\draw[->,blue,dashed,very thick] (v0) to[bend right=60] node[below] {$F_1$} (v2);
\draw[->,blue,dashed,very thick] (v2) to[bend left=40] node[above] {$F_2$} (v4);
\draw[->,blue,dashed,very thick] (v4) to[bend left=90,looseness=2] node[right] {$F_3$} (v6);
\draw[->,blue,dashed,very thick] (v6) to[bend left=90,looseness=2] node[below] {$F_4$} (v3);
\draw[->,blue,dashed,very thick] (v3) to[bend right=40] node[below] {$F_5$} (v5);
%\node[align=center] at (-3.6,2) {First meeting\\after 5 rounds};
\end{tikzpicture}
\end{document}
```

Phase 2: cycle entry point
- identify the first node where the tail encounters the cycle

```
CycleStart(s):
	slow = s
	fast = s
	
	// Phase 1: Detect if a cycle exists
	while fast is not null and fast.next is not null:
		slow = slow.next
		fast = fast.next.next
		
		if slow == fast:
			// Phase 2: Find the cycle's entry point
			slow = s
			while slow != fast:
				slow = slow.next
				fast = fast.next
			return slow // Starting node of the cycle
		
		return null // No cycle exists
```

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex,on grid]
\node[vertex,purple] (v3) at (0,0) {$3$};
\node[vertex,left=2 of v3] (v2) {$2$};
\node[vertex,left=2 of v2] (v1) {$1$};
\node[vertex,green,left=2 of v1,label=above:{$s$}] (v0) {$0$};
\node[vertex,above right=2.28cm and 1.66cm of v3] (v4) {$4$};
\node[vertex,blue,below right=.87cm and 2.68cm of v4,very thick] (v5) {$5$};
\node[vertex,below=2.82cm of v5] (v6) {$6$};
\node[vertex,below right=2.28cm and 1.66cm of v3] (v7) {$7$};
\foreach \a/\b in {v0/v1,v1/v2,v2/v3,v3/v4,v4/v5,v5/v6,v6/v7,v7/v3} {
  \draw[->] (\a)--(\b);
}
\draw[->,green,very thick] (v0) to[bend left=40] node[above] {$S_1$} (v1);
\draw[->,green,very thick] (v1) to[bend left=40] node[above] {$S_2$} (v2);
\draw[->,green,very thick] (v2) to[bend left=40] node[above] {$S_3$} (v3);
\draw[->,blue,dashed,very thick] (v5) to[bend left=40] node[right] {$F_1$} (v6);
\draw[->,blue,dashed,very thick] (v6) to[bend left=40] node[below] {$F_2$} (v7);
\draw[->,blue,dashed,very thick] (v7) to[bend left=40] node[left] {$F_3$} (v3);
\end{tikzpicture}
\end{document}
```

Correctness


```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning}
\tikzstyle{vertex}=[draw,circle,minimum size=18pt,inner sep=0pt]
\begin{document}
\begin{tikzpicture}[thick,>=Latex,on grid]
\node[vertex] (x) at (0,0) {$x$};
\node[vertex,left=2 of x] (s) {$s$};
\node[vertex,right=2 of x] (m) {$m$};
\draw[->] (s) to node[above] {$l$} (x);
\draw[->] (x) to[bend left=40] node[above] {$k$} (m);
\draw[->] (m) to[bend left=40] node[below] {$c-k$} (x);
\end{tikzpicture}
\end{document}
```

- phase 1

$$
\text{no cycle }\implies \text{fast pointer reaches the end, algorithm terminates}
$$
$$
\begin{gather*}
\begin{aligned}
\text{After }l\text{ steps:} &&& \begin{aligned}
&S: \ \text{at }x \\
&F: \ l \text{ steps beyond }x\text{, in the cycle}
\end{aligned}
\end{aligned} \\
\\
\text{Suppose }d \text{ is the forward distance between }S\text{ and }F \\
\\
d \equiv l \pmod c \implies 0\leq d < c \\
\\
\text{Every additional step, decreases the distance by }2-1= 1 \\
\\
d\text{ will decrease to 0 eventually} \\
\\
\\
\therefore \text{cycle} \implies \text{fast pointer catches the slow pointer}
\end{gather*}
$$
> notice that the distance will be closed in $<c+l$ steps, so the slow pointer will not complete a loop around the cycle

- phase 2

$$
\begin{gather*}
\begin{aligned}
S\text{ meets }F\text{ at }m: &&& \begin{aligned}
&D_{S}: \ l + k \\
&D_{F}: \ l + k + j c
\end{aligned}
\end{aligned} \\
\\
\begin{aligned}
D_{F} &= 2D_{S} \\
l + k + j c &= 2(l+k) \\
jc &= l+k
\end{aligned} \\
\\
S\text{ travels a distance of }l\text{ to reach }x \\
\\
\begin{aligned}
l&= jc - k \\
&=(j-1)c + (c-k)
\end{aligned} \\
\\
\therefore S\text{ travels a distance of }l\implies F\text{ travels }(j-1)\text{ loops and }(c-k)\text{, which is the same distance between }m\text{ and }x
\end{gather*}
$$

### Source
- [CP-Algorithms - Floyd's Linked List Cycle Finding Algorithm](https://cp-algorithms.com/others/tortoise_and_hare.html)
