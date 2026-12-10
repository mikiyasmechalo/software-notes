[[Advanced algorithm and problem solving]]

A naive analysis of `BUILD-MAX-HEAP` gives $O(n \log n)$ because it calls `MAX-HEAPIFY` $O(n)$ times, and each call takes at most $O(\log n)$ time.

To get a tighter $O(n)$ bound, account for the fact that `MAX-HEAPIFY`'s cost depends on the **height $h$ of the node** it is called on, not the full height of the heap:
- A node at height $h$ costs $O(h)$ because `MAX-HEAPIFY` can sift down at most $h$ levels.
- Most nodes are near the bottom of the heap (where $h$ is small): at height $h$, there are at most $\left\lceil \frac{n}{2^{h+1}} \right\rceil$ nodes.

---

### 1. Setting Up the Total Cost
Summing the cost over all heights $h$ from $0$ (leaves) up to $\lfloor \log_2 n \rfloor$ (the root) gives:
$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil ~~~O(h) = O\!\left(n \sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^{h+1}}\right)$$
*(Here, the ceiling is absorbed into the $O(\cdot)$ notation and $n$ is factored out of the sum.)*

Because every term $\frac{h}{2^{h+1}}$ is non-negative, extending the sum from $\lfloor \log_2 n \rfloor$ to $\infty$ gives an upper bound:
$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^{h+1}} < \sum_{h=0}^{\infty} \frac{h}{2^{h+1}}$$

If we can show that this infinite series converges to a constant, then the entire running time is $O(n \cdot \text{constant}) = O(n)$.

---

### 2. Deriving the Series Formula
For any $|x| < 1$, start with the standard geometric series:
$$\sum_{h=0}^{\infty} x^h = \frac{1}{1-x}$$

Differentiate both sides with respect to $x$:
$$\sum_{h=0}^{\infty} h x^{h-1} = \frac{1}{(1-x)^2}$$

Multiply both sides by $x$ to bring the exponent back to $x^h$:
$$\sum_{h=0}^{\infty} h x^h = \frac{x}{(1-x)^2}$$

---

### 3. Evaluating at $x = \frac{1}{2}$

Notice that $\frac{h}{2^h}$ can be written as $h \left(\frac{1}{2}\right)^h$. Matching this with $h x^h$ gives $x = \frac{1}{2}$ (which satisfies $|x| < 1$).

Substituting $x = \frac{1}{2}$ into the right-hand side $\frac{x}{(1-x)^2}$:
$$\sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{(1/2)^2} = \frac{1/2}{1/4} = 2$$

Now adjust the denominator from $2^h$ to $2^{h+1}$ by factoring out $\frac{1}{2}$:
$$\sum_{h=0}^{\infty} \frac{h}{2^{h+1}} = \frac{1}{2} \sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1}{2} \cdot 2 = 1$$

---

### 4. Conclusion

Even though the numerator $h$ grows, the denominator $2^{h+1}$ grows exponentially faster, so the infinite sum converges to $1$. Therefore:
$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^{h+1}} < 1$$

Plugging this constant bound back into the total cost gives a linear running time:
$$O\!\left(n \sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^{h+1}}\right) = O(n \cdot 1) = O(n).$$
