# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Coutinho–Baptista conjecture on perfect state transfer in trees under the normalized Laplacian

## Original statement

    Let $T$ be a finite unweighted tree, with adjacency matrix $A$ and diagonal degree matrix $D$. Define its normalized Laplacian $\mathcal{L}$ and the corresponding continuous-time quantum walk $U(t)$ by
    $$
    \mathcal{L}=D^{-1/2}(D-A)D^{-1/2},\qquad U(t)=\exp(it\mathcal{L}).
    $$
    For a vertex $a$, let $e_a$ be its coordinate unit vector. Perfect state transfer from $a$ to $b$ means that there exist a real time $\tau$ and a complex scalar $\lambda$ with $|\lambda|=1$ such that $U(\tau)e_a=\lambda e_b$.
    
    Is it true that for every such tree with at least four vertices and every pair of distinct vertices $a,b$, there is no perfect state transfer from $a$ to $b$? This is the conjecture excluding the paths on two and three vertices.

## Source or original work

    Gabriel Coutinho and Pedro Ferreira Baptista. Quantum Walks in the Normalized Laplacian. arXiv:2209.04668v1 (2022). Journal version DOI 10.1080/03081087.2023.2236282. §5, Conclusion, final paragraph, pp. 12–13, with the conjecture on p. 13. See §4, p. 9, for the earlier formulation, §2, p. 2, equation (1) and its preceding definitions for the Hamiltonian and evolution, and §3, p. 4, for the definition of perfect state transfer.

## Definitions and assumptions

    Here a tree is a connected acyclic simple undirected graph. The vertex set may be labelled $0,\ldots,n-1$, where $n\ge 4$. Every degree is positive on this domain, so $D^{-1/2}$ has diagonal entries $1/\sqrt{\deg(v)}$. The two vertices may belong to either the same or different bipartition classes.
