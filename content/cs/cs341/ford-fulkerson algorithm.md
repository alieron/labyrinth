---
tags:
  - to_review
  - cs341/chapter5
  - cs/graph_algorithms
complete: false
prev: /labyrinth/notes/cs/cs341/max_flow_&_min_cut
pred: "[max flow & min cut](/labyrinth/notes/cs/cs341/max_flow_&_min_cut)"
succ: "[edmonds-karp algorithm](/labyrinth/notes/cs/cs341/edmonds-karp_algorithm)"
next: /labyrinth/notes/cs/cs341/disjoint_paths

---
### Summary
- Ford-Fulkerson repeatedly augments along any $s\to t$ path in the residual graph
- For integer capacities its path-dependent bound is $O(E|f^*|)$

### Concept

```
FordFulkerson(G,s,t,c):
	for each edge e in G:
		f(e) = 0
	
	while there is s,t-path P in G_f:
		f = augment(P,f)
		update G_f
	
	return f
```

$O(k(n+m))$


#### Augmentation loop
- Find any $s\to t$ residual path
- Compute its bottleneck capacity $\Delta$
- Increase forward flow and decrease reverse flow by $\Delta$
- Stop when no augmenting path remains

#### Residual invariants
- Maintain capacity constraints and flow conservation after every augmentation
- Use reverse edges to represent cancellation of earlier choices
- Relate termination to [max flow & min cut > Max-flow min-cut theorem](/labyrinth/notes/cs/cs341/max_flow_&_min_cut#Max-flow_min-cut_theorem)

#### Integer capacities
- Each augmentation raises integral flow by at least one
- At most $|f^*|$ augmentations are then possible
- Research nontermination examples with irrational capacities

#### Path selection
- Bad choices can repeatedly augment by a small amount
- [edmonds-karp algorithm](/labyrinth/notes/cs/cs341/edmonds-karp_algorithm) uses [BFS](/labyrinth/notes/cs/cs2040s/BFS) for a polynomial bound
- [dinic's algorithm](#) sends blocking flows in layered residual graphs

#### Research directions
- Compare [DFS](/labyrinth/notes/cs/cs2040s/DFS) path selection against capacity scaling
- Identify cases where unit capacities make the basic method adequate
- Trace the reduction from [bipartite matching](#) to integral max flow
- Check overflow and residual-edge representation choices

### Sources
- [Ford-Fulkerson method](https://en.wikipedia.org/wiki/Ford%E2%80%93Fulkerson_algorithm)
- [CP-Algorithms Edmonds-Karp](https://cp-algorithms.com/graph/edmonds_karp.html)
