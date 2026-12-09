---
tags:
  - cs/competitive
  - cs/algorithms
  - cs/graphs
  - to_review
complete: false
prev: /labyrinth/notes/cs/cs341/ford-fulkerson_algorithm
next: #

---
### Summary
- Edmonds-Karp is Ford-Fulkerson with shortest residual paths found by [BFS](/labyrinth/notes/cs/cs2040s/BFS)
- Its capacity-independent bound is $O(VE^2)$

### Concept

#### Augmentation
- BFS traverses only residual edges with positive capacity
- Parent edge references reconstruct the source-to-sink path
- The path bottleneck determines the augmentation amount
- Reverse residual capacities support cancellation

#### Polynomial bound
- Shortest augmenting-path length never decreases
- Every augmentation saturates an edge on a shortest path
- A critical edge can recur only after distance labels increase
- The standard analysis bounds augmentations by $O(VE)$
- Each BFS costs $O(E)$ with adjacency lists

#### Implementation checks
- Reset parent state before each BFS
- Store parent edge indices rather than only parent vertices
- Handle antiparallel original edges with explicit reverse indices
- Use a wide capacity and flow type

#### Comparison
- More predictable than [ford-fulkerson algorithm](/labyrinth/notes/cs/cs341/ford-fulkerson_algorithm) path selection
- Simpler but often slower than [dinic's algorithm](#)
- Useful as a reference implementation for moderate graphs

#### Research directions
- Work through the critical-edge proof carefully
- Identify graph families approaching the worst-case bound
- Compare behavior on unit-capacity matching networks
- Relate the stopping condition to [max flow & min cut > Max-flow min-cut theorem](/labyrinth/notes/cs/cs341/max_flow_&_min_cut#Max-flow_min-cut_theorem)

### Sources
- [CP-Algorithms Edmonds-Karp](https://cp-algorithms.com/graph/edmonds_karp.html)
- [Edmonds-Karp algorithm](https://en.wikipedia.org/wiki/Edmonds%E2%80%93Karp_algorithm)
