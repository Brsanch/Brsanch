# Bryan Sanchez

Independent Researcher · Applied PDEs, Combinatorial Optimization, Computer-Assisted Proofs & LLM Evaluation

ORCID: [0009-0000-6080-5407](https://orcid.org/0009-0000-6080-5407)

**Results, with how each was checked and how to check it yourself:** <https://brsanch.github.io>

Research in singular self-similar blowup for nonlocal fluid equations, exact algebraic and spectral bounds in combinatorics, computer-assisted proofs with interval/ball arithmetic and SAT/CP-SAT certification, and mechanistic evaluation of language model behavior.

---

### Selected Manuscripts & Publications

- **Algebraic Gram Feasibility and Spectral Branch-and-Bound for the Hadamard Maximal Determinant Problem** (*Preprint*, 2026)  
  Infinite-family Gram obstruction for $n = 4k + 2 \ge 10$, upper bounds below Ehlich–Wojtas for all exceptional $n \equiv 2 \pmod 4 \le 100$, the full integer-step bound $D(34) < 65 \cdot 32^{16}$, and exact algebraic closures at $n = 29$ and $n = 33$.  
  [Code & Manuscript](https://github.com/Brsanch/hadamard-maxdet)

- **Computer-Assisted Existence, Parameter Continuation, and Weighted-$L^2$ Spectral Stability of a Half-Plane 1D-gSQG Self-Similar Profile** (*Preprint. Not peer reviewed.*, 2026)  
  A computer-assisted proof of a self-similar blow-up profile and its linear stability for a one-dimensional fluid model at exponent $\alpha = 1/4$.  
  [Code & Manuscript](https://github.com/Brsanch/hqsw-halfplane-cap) · DOI [10.5281/zenodo.24634322](https://doi.org/10.5281/zenodo.24634322)

- **Linear Spectral Theory and Conditional Nonlinear Stability of the Singular Self-Similar Profile of the 1D Hou–Luo Model** (*Preprint*, 2026)  
  Exact Mellin conjugation of the linearization at the singular Chen–Huang–Li profile to the transport–damping operator $-2\partial_z - e^{-z/2}$, giving an explicit semigroup and spectrum, and nonlinear stability in a restricted class (pure-step perturbations, pinned support edge, small data, one real condition). Perturbations of $\Theta$ or of the support, and smooth data, remain open.  
  [Code & Manuscript](https://github.com/Brsanch/singular-blowup-1d)

- **Existence and Sporadic Non-GRS Construction of $\mathbb{F}_{16}$- and $\mathbb{F}_4$-Linear Ququart Quantum MDS Codes** (*Preprint*, 2026)  
  Explicit non-GRS $[[11, 3, 5]]_4$ quantum MDS code (raising the $[[11, 3]]_4$ table entry from distance $4$ to the optimal $5$), nonexistence of $[[10, 2, 5]]_4$ among $\mathbb{F}_{16}$-linear and $\mathbb{F}_4$-linear codes, and resolution of all $29$ Singleton-admissible ququart QMDS parameters with $5 \le d \le 9$ and $9 \le n \le 17$ within those linear classes, with SAT/LRAT certificates checked by `lrat-check` and `cake_lpr`.  
  [Code & Certificates](https://github.com/Brsanch/ququad-qmds-classification)

- **Contrastive Pretraining Teaches Format Generation, Not Behavioral Knowledge** (*Proceedings of the 1st Conference For AI Scientists, CAISc 2026*)  
  Contrastive pairs in 5% of training blocks (0.11% of tokens) break the free-generation behavioral bottleneck in small language models, outperforming 5× larger vanilla models on bias and sycophancy via format enablement rather than new factual storage.  
  [Code & Paper](https://github.com/Brsanch/contrastive-pretraining)

---

### Software Packages

| Package | Description |
|---------|-------------|
| [noethersolve](https://pypi.org/project/noethersolve/) | Verified computational calculators, conservation-law checks, and consistency-based claim verification for AI agents (MCP and CLI). |
| [rho-eval](https://pypi.org/project/rho-eval/) | Behavioral auditing and shortcut-detection toolkit for language models across 8 behavioral dimensions using offline confidence probes. |
