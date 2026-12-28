# Papers

Research manuscripts by Chao Lin in smooth dynamics.

## Low-Dimensional Counterexamples to the Shub Entropy Conjecture

**Chao Lin** · Working draft · [PDF](Low-Dimensional%20Counterexamples%20to%20the%20Shub%20Entropy%20Conjecture.pdf) · [LaTeX source](Low-Dimensional%20Counterexamples%20to%20the%20Shub%20Entropy%20Conjecture.tex)

### How the project began

I began working on this problem on October 7, 2026, when I asked Codex to walk me through OpenAI’s [*A $C^1$ Counterexample to the Entropy Conjecture*](https://github.com/openai/math/blob/main/preprints/A-C1-Counterexample-to-the-Entropy-Conjecture-September-25-2026/article.pdf). This is very difficult to read and things come from that time led to the constructions in this manuscript.

Shub asked whether every $C^1$ self-map $f$ of a closed smooth manifold satisfies

$$h_{\mathrm{top}}(f)\geq \log \rho(f_*),$$

where $\rho(f_*)$ is the spectral radius of the induced map on real homology, taken over all degrees.

OpenAI constructed a noninvertible $C^1$ map with zero topological entropy and eigenvalue $2$ on second homology. In his expository note of October 11, 2026, *A Counterexample to the Shub Entropy Conjecture*, Andrey Gogolev rewrote OpenAI’s construction in dimension seven for every prescribed finite $r$ and indicated a reduction to dimension six in Remark 8.2. His Remarks 8.3 and 8.4 discuss invertibility and the possibility of having only finitely many points of each period. Both questions are central to this project.

### Results by dimension

Fix a finite integer $r\geq 1$. The map may depend on $r$. The table concerns closed connected smooth manifolds.

| Dimension | Noninvertible $C^r$ map | $C^r$ homeomorphism with continuous inverse not of class $C^1$ | $C^r$ diffeomorphism with $C^r$ inverse |
| --- | --- | --- | --- |
| 1 | Holds | Holds | Holds |
| 2 | Holds | Holds | Holds |
| 3 | Undecided here | Holds | Holds |
| 4 | **A** | Undecided here | Undecided here |
| 5 | A × id | **B** | Undecided here |
| 6 | A × id | B × id | **C** |
| 7 | A × id | B × id | C × id |
| Every $n\geq 8$ | A × id | B × id | C × id |

**Holds** refers to known bounds. [Manning’s first-homology bound](https://www.numdam.org/item/AST_1976__40__141_0/) and the degree bound of Misiurewicz and Przytycki cover dimensions one and two. In dimension three, applying Manning’s bound to a homeomorphism and its inverse and using duality gives the result. [Yomdin’s theorem](https://doi.org/10.1007/BF02766215) covers $C^\infty$ maps in every dimension.

**Undecided here** means that this project gives no conclusion in that case.

**A, B and C** refer to the three constructions in this manuscript. Each has zero topological entropy. The entries marked **× id** follow by taking the product with the identity on a sphere of the required dimension.

- **Theorem A.** On $S^2\times S^2$, the homological spectral radius can be any integer $d\geq2$. The $k$th iterate has exactly $d^k+3$ fixed points, all nondegenerate.
- **Theorem B.** In dimension five, the forward map is $C^r$ and the inverse is continuous but fails to be $C^1$.
- **Theorem C.** In dimension six, the map and its inverse are both $C^r$.

In B and C the homological spectral radius is $(1+\sqrt{5})/2$, and every invariant probability measure is supported on the fixed point set.

### Status of the manuscript

I developed this draft with assistance from ChatGPT and Codex. I am still working through the proofs. 

**I will not submit this manuscript or otherwise seek publication until I fully understand every step of the proofs myself.**
