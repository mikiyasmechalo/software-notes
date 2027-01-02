[[Advanced algorithm and problem solving]] 
## Theorem
A directed graph $G = (V, E)$ is a **DAG** (Directed Acyclic Graph) **if and only if** it has a **topological sort**.

Because this is an "if and only if" ($\iff$) statement, we prove two independent directions:
1. If $G$ has a topological sort, then $G$ is a DAG.
2. If $G$ is a DAG, then $G$ has a topological sort.

## Part 1: If a directed graph has a topological sort, then it is a DAG

**Proof (by contrapositive):**
Instead, we prove the logically equivalent statement: *if a directed graph is **not** a DAG, then it cannot have a topological sort.*
- Suppose $G$ is not a DAG. Then $G$ contains at least one directed cycle:
	$$v_1 \to v_2 \to \dots \to v_k \to v_1$$
- **Case $k = 1$ (self-loop):** The cycle is a single edge $(v_1, v_1)$. A topological sort would require $v_1$ to appear before itself, which is impossible.
- **Case $k \ge 2$:**
	- Because there is a directed path $v_1 \to v_2$, vertex $v_1$ must appear **before** $v_2$ in any valid topological sort.
	- Because there is also a directed path $v_2 \to \dots \to v_k \to v_1$, following the edge-ordering rule along the path requires $v_2$ to appear **before** $v_1$ in any valid topological sort.
	- (More generally, the vertices on the path must satisfy $\text{pos}(v_1) < \text{pos}(v_2) < \dots < \text{pos}(v_k) < \text{pos}(v_1)$, which is a contradiction.)

Therefore, no valid topological ordering can exist when $G$ has a cycle. By contraposition, if a directed graph has a topological sort, it must be a DAG. $\blacksquare$

## Part 2: If a directed graph is a DAG, then it has a topological sort

**Proof (by induction on the number of vertices $n = \vert V \vert$):**

### Base case ($n = 1$)
- A graph with a single vertex $v_1$ (and no self-loop, since it is a DAG) has no cycles, so it is a DAG.
- Its only ordering is $(v_1)$. Since there are no edges between distinct vertices, the topological ordering condition is satisfied vacuously.

### Induction hypothesis
- Assume that **every** DAG with $n$ vertices has a topological sort.

### Induction step ($n \to n + 1$)
Consider an arbitrary DAG $G = (V, E)$ with $n + 1$ vertices.

1. **Find a vertex $v_0$ with in-degree $\deg^-(v_0) = 0$ (a source vertex).**
	- *Sub-proof (by contradiction):*
		- Suppose every vertex in $G$ has $\deg^-(v) \ge 1$.
		- Start at any vertex $u_0$ and repeatedly follow an incoming edge backwards:
			$$u_0 \leftarrow u_1 \leftarrow u_2 \leftarrow \dots$$
		- Since $G$ has only $n + 1$ (finitely many) vertices, by the Pigeonhole Principle we must eventually revisit some vertex: $u_i = u_j$ for some $i < j$.
		- Reversing that segment gives a directed cycle $u_j \to u_{j-1} \to \dots \to u_i$, contradicting that $G$ is a DAG.
		- Therefore, $G$ must have at least one vertex $v_0$ with $\deg^-(v_0) = 0$.

2. **Remove $v_0$ and all its outgoing edges to obtain a graph $G'$ with $n$ vertices.**
	- Since $G$ had no cycles and we only removed a vertex and edges (never added any), $G'$ cannot contain any cycles.
	- Thus $G'$ is a DAG with $n$ vertices.

3. **Apply the induction hypothesis to $G'$.**
	- Since $G'$ is a DAG with $n$ vertices, it has a valid topological sort, say:
		$$v_1, v_2, \dots, v_n$$

4. **Place $v_0$ at the front of the ordering for $G$:**
	$$v_0, v_1, v_2, \dots, v_n$$
	- Check every directed edge $(u, w) \in E$:
		- If $u = v_0$, then $v_0$ is first in the list, so $u$ appears before $w$.
		- It is impossible for $w = v_0$, because $\deg^-(v_0) = 0$ (no edges enter $v_0$).
		- If neither $u$ nor $w$ is $v_0$, then $(u, w)$ is an edge in $G'$, so by the induction hypothesis $u$ already appears before $w$ in $v_1, v_2, \dots, v_n$.

Hence $v_0, v_1, \dots, v_n$ is a valid topological sort of $G$. By mathematical induction, every DAG has a topological sort. $\blacksquare$ 

---

## Algorithmic Takeaway
Part 2 directly gives **Kahn's algorithm**: repeatedly find a vertex with in-degree $0$, place it next in the ordering, and remove it along with its outgoing edges until the graph is empty.
