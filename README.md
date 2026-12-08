# Infinite Graphs and Randomness

**Undergraduate Project (UGP, CS496/CS497), Department of CSE, IIT Kanpur**
**Authors:** Achyuth Warrier and Ashik Stenny
**Supervisor:** Dr. Satyadev Nandakumar

This repository holds the report and slides from a two-semester research project on random graphs. The central question was what it means for a graph to be "random". We came at it from three directions:

- **Probabilistic:** the finite Erdős–Rényi model $G(n,p)$ and its threshold phenomena.
- **Structural:** quasi-random and algebraic constructions that behave as if random.
- **Infinite:** the countably infinite random graph (the Rado graph).

Alongside these, we looked at an algorithmic view of randomness through Kolmogorov complexity and incompressibility.

The project was an exploration of the area. The theorems are established results from the literature. Our work was to study them, work through the proofs, connect the different notions of randomness, and present them in a series of talks to our supervisor, ending in a survey report. The main text we followed was Anthony Bonato's *A Course on the Web Graph* (AMS, 2008), chapters 1–3 and 6, with the primary papers listed below.

---

## What's in here

| File | What it is |
|---|---|
| [`report_ugp.pdf`](report_ugp.pdf) | **Final report**: *Infinite Graphs and Randomness*. A 3-page survey that pulls the whole project together. Start here. |
| [`Final_presentation.pdf`](Final_presentation.pdf) | **Final talk** (30 slides). Covers random graphs, n-e.c. graphs, quasi-randomness and Paley graphs, then the infinite random graph and the back-and-forth proof. |
| [`first_ppt.pdf`](first_ppt.pdf) | **Talk 1: graph theory and probability foundations** (23 slides). Covers homomorphisms, embeddings, chromatic and clique numbers, probability spaces, and Markov's and Chebyshev's inequalities. |
| [`second_ppt.pdf`](second_ppt.pdf) | **Talk 2: the web graph and random graphs** (42 slides). Covers web graph structure, Ramsey bounds via the probabilistic method, n-e.c. graphs, quasi-randomness, Paley graphs, and strongly regular constructions. |

The two decks were developed jointly. They are also in Ashik's copy of the project at [ashik0204/ugp_random_graphs](https://github.com/ashik0204/ugp_random_graphs).

---

## Topics covered

### 1. Finite random graphs: $G(n,p)$

Each of the $\binom{n}{2}$ edges is present independently with probability $p$, so a fixed labelled graph $G$ has probability

$$\Pr[G] = p^{|E(G)|}(1-p)^{\binom{n}{2}-|E(G)|}.$$

A property holds **asymptotically almost surely (a.a.s.)** if its probability tends to 1 as $n \to \infty$.

**Thresholds and threshold exponents.** A property $P$ has threshold $p_c(n)$ if $\Pr[G(n,p) \models P]$ tends to $0$ when $p \ll p_c$ and to $1$ when $p \gg p_c$. Classic examples:

| Property | Threshold $p_c(n)$ |
|---|---|
| Giant component appears | $1/n$ |
| Connectivity | $\log n / n$ |
| Contains a fixed graph $H$ | $n^{-1/m(H)}$, where $m(H) = \max_{H' \subseteq H} e(H')/v(H')$ |

The exponent $-1/m(H)$ is set by the densest subgraph of $H$. Below it the expected number of copies of that densest part tends to $0$ (first moment). Above it a second-moment argument shows copies appear a.a.s.

**Ramsey numbers via the probabilistic method.**

$$2^{n/2} < R(n) \le 2^{2n-3}.$$

The upper bound comes from the classical recursive argument. The lower bound is Erdős's random colouring argument: in $G(N, 1/2)$ the expected number of monochromatic $n$-sets is less than 1 when $N \le 2^{n/2}$.

### 2. Adjacency properties: n-existentially closed graphs

A graph is **n-e.c.** if, for all disjoint vertex sets $A, B$ with $|A \cup B| = n$, some vertex outside $A \cup B$ is joined to every vertex of $A$ and to no vertex of $B$.

- For constant $p \in (0,1)$, $G(n,p)$ is n-e.c. a.a.s. The proof is a union bound: the failure probability is about $n^k \left(1 - p^{|A|}(1-p)^{|B|}\right)^{n-k}$, which tends to $0$.
- **Smallest examples.** $K_3 \,\square\, K_3$ (the Cartesian product of two triangles) is 2-e.c. on 9 vertices, so $m_{ec}(2) = 9$. For the 3-e.c. case the known bounds are $20 \le m_{ec}(3) \le 28$. Our slides include a hand-worked check of the $K_3 \,\square\, K_3$ case.

### 3. Quasi-random graphs

A deterministic graph sequence is **quasi-random** if it behaves like $G(n, 1/2)$. Chung, Graham and Wilson showed that the following properties are equivalent:

- **P1.** Edge counts on every vertex subset: $e(X) = \tfrac14 |X|^2 + o(n^2)$.
- **P2.** Four-cycle counts: $N_S(C_4, G_n) \le (1+o(1))\, n^4/16$.
- **P3.** Induced subgraph counts: $N_{IS}(H, G_n) = (1+o(1))\, n^t 2^{-\binom{t}{2}}$.
- **P4.** Co-degree regularity.
- **P5.** Common-neighbourhood regularity: $\sum_{u,v} \left|s(u,v) - n/2\right| = o(n^3)$, where $s(u,v)$ counts the vertices joined to both or neither of $u$ and $v$.
- **P6.** Spectrum: $\lambda_1 = (1+o(1))\, n/2$ and every other eigenvalue is $o(n)$.

If a sequence satisfies any one of P1–P6, it satisfies all of them.

**Paley graphs.** For a prime power $q \equiv 1 \pmod 4$, the Paley graph $P_q$ joins $x$ and $y$ in $\mathbb{F}_q$ when $x - y$ is a nonzero square. In the slides we prove that $s(u,v) = (q-3)/2$ for every pair. Summing over all pairs then gives a total of $O(q^2) = o(q^3)$, so Paley graphs satisfy P5 and are quasi-random. A further result: if $q > n^2 2^{2n-2}$, then $P_q$ is n-e.c.

The second talk also covers the following:
- strongly regular graphs
- the Weil character-sum bound
- affine-plane constructions of n-e.c. graphs

### 4. Infinite random graphs: the Rado graph

Let $G(\mathbb{N}, p)$ be the random graph on the natural numbers in which each pair is joined independently with probability $p$.

- **Theorem.** With probability 1, $G \in G(\mathbb{N}, p)$ is **existentially closed (e.c.)**: for any finite disjoint $A, B$, some vertex is joined to all of $A$ and none of $B$.
- **Theorem (back-and-forth).** Any two countable e.c. graphs are isomorphic. The proof builds the isomorphism in stages. Even stages map the next unmapped vertex forward, and odd stages pull one back, using the e.c. property each time to find a correctly joined witness.
- **Corollary.** With probability 1, all graphs in $G(\mathbb{N}, p)$ are isomorphic, for every $0 < p < 1$. This unique graph is the **Rado graph** $R$.
- **Universality.** Every countable graph embeds as an induced subgraph of $R$. The embedding is built one vertex at a time using e.c.
- **Explicit constructions.**
  - The deterministic limit $R^*$: at each step, add a new vertex $z_S$ for every subset $S$ of the current vertices.
  - Rado's binary construction: join $i < j$ when the $i$-th bit of $j$ is 1.

  In the binary construction, a witness for $A = \{i_1, \dots, i_m\}$ and $B = \{j_1, \dots, j_n\}$ is $z = 2^{i_1} + \dots + 2^{i_m} + 2^{j_n + 1}$.

**Why it matters for the web.** The dynamic web can generate unboundedly many pages, so infinite graph limits are a natural model. Infinite graphs also allow behaviour finite ones cannot. For example, a graph can be mutually embeddable with infinitely many non-isomorphic graphs.

### 5. Randomness as incompressibility: Kolmogorov complexity

We also explored, at an introductory level, a different notion of randomness. The **Kolmogorov complexity** $K(x)$ of a string $x$ is the length of the shortest program that outputs $x$. A string is **incompressible** (algorithmically random) if $K(x)$ is close to its length. A simple counting argument shows that most strings are incompressible.

A graph on $n$ labelled vertices can be encoded as a string of $\binom{n}{2}$ adjacency bits. This leads to the idea of a **Kolmogorov-random graph**: one whose adjacency string cannot be compressed by much. Such graphs turn out to share the "typical" properties of $G(n, 1/2)$:

- vertex degrees close to $n/2$
- diameter 2
- the n-e.c. property for small n

The reason is that any noticeable deviation from these properties could be used to describe the graph more compactly. This is the **incompressibility method**: to show a property holds for almost all graphs, show that a graph without it would be compressible.

The infinite case is analogous. An infinite random bit sequence used as the adjacency data of a graph on $\mathbb{N}$ gives an e.c. graph, and hence the Rado graph.

We looked at these ideas for intuition and connections, not in full technical detail. They are not covered in the report or slides.

---

## Research directions

These are questions that came out of the exploration. They are open directions we found interesting, not results.

- **Comparing notions of randomness.** How do probabilistic randomness ($G(n,p)$), quasi-randomness (properties P1–P6) and algorithmic randomness (incompressibility) relate quantitatively? Which quasi-random properties follow from a given compression bound?
- **Explicit n-e.c. graphs.** Explicit constructions such as Paley graphs need $q$ exponential in $n$ to be n-e.c. How small can explicit n-e.c. graphs be? Little is known about $m_{ec}(n)$ beyond small cases.
- **Growing networks.** For dynamic, web-like networks: which growth processes converge to the Rado graph, and which give genuinely different infinite limits?

---

## References

1. A. Bonato, *A Course on the Web Graph*, AMS Graduate Studies in Mathematics, 2008.
2. N. Alon, J. Spencer, *The Probabilistic Method*, Wiley, 2000.
3. B. Bollobás, *Random Graphs*, 2nd ed., Cambridge University Press, 2001.
4. P. Erdős, A. Rényi, "On random graphs I," *Publicationes Mathematicae Debrecen* 6 (1959).
5. F. R. K. Chung, R. L. Graham, R. M. Wilson, "Quasi-random graphs," *Combinatorica* 9 (1989).
6. A. Blass, G. Exoo, F. Harary, "Paley graphs satisfy all first-order adjacency axioms," *J. Graph Theory* 5 (1981).
7. B. Bollobás, A. Thomason, "Graphs which contain all small graphs," *European J. Combin.* 2 (1981).
8. A. Bonato, K. Cameron, "On an adjacency property of almost all graphs," *Discrete Math.* 231 (2001).
9. R. Rado, "Universal graphs and universal functions," *Acta Arithmetica* 9 (1964).
10. S. Janson, T. Łuczak, A. Ruciński, *Random Graphs*, Wiley, 2000.
11. M. Li, P. Vitányi, *An Introduction to Kolmogorov Complexity and Its Applications*, Springer (see the chapter on the incompressibility method and Kolmogorov-random graphs).

## Acknowledgement

We thank Dr. Satyadev Nandakumar for his guidance and for the weekly discussions throughout the project.
