# Bryan Sanchez

Independent Researcher · Applied PDEs, Combinatorial Optimization, Computer-Assisted Proofs & LLM Evaluation

ORCID: [0009-0000-6080-5407](https://orcid.org/0009-0000-6080-5407)

X: [@Branchez7](https://x.com/Branchez7)

**Results, with how each was checked and how to check it yourself:** <https://brsanch.github.io>

Research in singular self-similar blowup for nonlocal fluid equations, exact algebraic and spectral bounds in combinatorics, computer-assisted proofs with interval/ball arithmetic and SAT/CP-SAT certification, and mechanistic evaluation of language model behavior.

---

### Selected Manuscripts & Publications

[Selected coding theory and finite geometry preprints](https://brsanch.github.io/publications/) · Manuscripts, abstracts and verification code

- **Sharp Wedge–Herglotz Inequalities, Carleson Quadratic Damping, and Structural Identities for the 1D Viscous Hou–Luo System** (*Preprint. Not peer reviewed.*, 2026)  
  Purely analytic harmonic-analysis inequalities for $W_\alpha = S - \alpha f$ (sharp weak-$L^1$ law, sharp global Cauchy–Wedge $L^{4/3}$ inequality, Wedge–Herglotz Morrey, $\mathrm{BMO}$-to-$L^{4/3}$, and Shock-2 reference envelope), sharp pointwise Littlewood–Paley and single-interval Carleson–$Q(f)$ oscillation bounds ($C_0 < 67$), zero-flux traveling-wave integrating factor and conditional asymptotics, pathwise viscosity-free stochastic-Lagrangian representation, weighted Sobolev local well-posedness, and analytic obstructions to five auxiliary closure mechanisms. All PDE proofs are handwritten with 19 extracted scalar lemmas checked in Lean 4; the finite-horizon quarter-power concentration problem remains open.  
  [Code & Manuscript](https://github.com/Brsanch/hl1d-wedge-carleson) · [Result Page](https://brsanch.github.io/results/hl1d-wedge-carleson/) · DOI [10.5281/zenodo.25506448](https://doi.org/10.5281/zenodo.25506448)

- **Algebraic Gram Feasibility and Spectral Branch-and-Bound for the Hadamard Maximal Determinant Problem** (*Preprint*, 2026)  
  Infinite-family Gram obstruction for $n = 4k + 2 \ge 10$, upper bounds below Ehlich–Wojtas for all exceptional $n \equiv 2 \pmod 4 \le 100$, the full integer-step bound $D(34) < 65 \cdot 32^{16}$, and exact algebraic closures at $n = 29$ and $n = 33$.  
  [Code & Manuscript](https://github.com/Brsanch/hadamard-maxdet) · DOI [10.5281/zenodo.24655333](https://doi.org/10.5281/zenodo.24655333)

- **Computer-Assisted Existence, Parameter Continuation, and Weighted-$L^2$ Spectral Stability of a Half-Plane 1D-gSQG Self-Similar Profile** (*Preprint*, 2026)  
  A computer-assisted proof of a self-similar blow-up profile and its linear stability for a one-dimensional fluid model at exponent $\alpha = 1/4$.  
  [Code & Manuscript](https://github.com/Brsanch/hqsw-halfplane-cap) · DOI [10.5281/zenodo.24640947](https://doi.org/10.5281/zenodo.24640947)

- **Computer-Assisted Enclosures for the Critical 1D Generalized SQG Profile and Algebraic Compactification for Half-Plane Profiles** (*Preprint*, 2026)  
  60-digit interval- and FLINT/Arb ball-arithmetic computer-assisted proof of local uniqueness, support-radius enclosure $L^*(1/2) \in [14.30328480,\, 14.30329784]$, global positivity on $[0, 1)$, and leading eigenvalue enclosure for the critical $\alpha = 1/2$ 1D gSQG profile, together with algebraic compactification for half-plane profiles.  
  [Code & Manuscript](https://github.com/Brsanch/sqg-selfsimilar-cap)

- **Linear Spectral Theory and Conditional Nonlinear Stability of the Singular Self-Similar Profile of the 1D Hou–Luo Model** (*Preprint*, 2026)  
  Exact Mellin conjugation of the linearization at the singular Chen–Huang–Li profile to the transport–damping operator $-2\partial_z - e^{-z/2}$, giving an explicit semigroup and spectrum, and nonlinear stability in a restricted class (pure-step perturbations, pinned support edge, small data, one real condition). Perturbations of $\Theta$ or of the support, and smooth data, remain open.  
  [Code & Manuscript](https://github.com/Brsanch/singular-blowup-1d) · DOI [10.5281/zenodo.24661946](https://doi.org/10.5281/zenodo.24661946)

- **Linear Stability, Exact Mellin Conjugation, and Nonlinear Stability of Singular Self-Similar Profiles in the Generalized Constantin–Lax–Majda Model** (*Preprint*, 2026)  
  Exact Mellin stability spectra across $a < 0$, a second singular self-similar family intersecting Branch I transcritically at $a = -1$, exact two-Gamma conjugation, weighted Sobolev nonlinear stability from non-analytic data, and WENO5 dynamic-rescaling simulations.  
  [Code & Manuscript](https://github.com/Brsanch/gclm-singular-stability) · DOI [10.5281/zenodo.24791595](https://doi.org/10.5281/zenodo.24791595)

- **Certified Optimality and a Spanning-Tree Core Diameter Bound for 2D HP Lattice Protein Folding** (*Under review*, 2026)  
  Exact spanning-tree H-core diameter bound over $\mathbb{Z}^2$ and independent multi-solver (CP-SAT, HiGHS, PicoSAT, CaDiCaL) DRAT/LRAT certification establishing unconditional optimality for canonical 2D HP benchmarks S5–S9, including $C^*(\mathrm{S6}) = 19$.  
  [Code & Manuscript](https://github.com/Brsanch/hp-folding)

- **Exact Bounds and Graph-State Constructions for Qutrit Stabilizer Codes and Stabilizer AME States** (*Preprint*, 2026)  
  No $[[11, 2, 5]]_3$ stabilizer code exists; no stabilizer $\mathrm{AME}(15, 3)$ state ($[[15, 0, 8]]_3$ code) exists, so with prior results a stabilizer $\mathrm{AME}(n, 3)$ state exists iff $n \in \{2, 3, 4, 5, 6, 7, 9, 10\}$; two local-Clifford-inequivalent $[[15, 0, 7]]_3$ graph states. All 164 archived CNF+LRAT proofs are checked by `lrat-check` and the formally verified checker `cake_lpr`.  
  [Code & Certificates](https://github.com/Brsanch/qutrit-stabilizer-ame)

- **Existence and Sporadic Non-GRS Construction of $\mathbb{F}_{16}$- and $\mathbb{F}_4$-Linear Ququart Quantum MDS Codes** (*Preprint*, 2026)  
  Explicit non-GRS $[[11, 3, 5]]_4$ quantum MDS code (raising the $[[11, 3]]_4$ table entry from distance $4$ to the optimal $5$), nonexistence of $[[10, 2, 5]]_4$ among $\mathbb{F}_{16}$-linear and $\mathbb{F}_4$-linear codes, and resolution of all $29$ Singleton-admissible ququart QMDS parameters with $5 \le d \le 9$ and $9 \le n \le 17$ within those linear classes, with SAT/LRAT certificates checked by `lrat-check` and `cake_lpr`.  
  [Code & Certificates](https://github.com/Brsanch/ququad-qmds-classification) · DOI [10.5281/zenodo.24689941](https://doi.org/10.5281/zenodo.24689941)

- **Contrastive Pretraining Teaches Format Generation, Not New Behavioral Knowledge** (*Accepted, CAISc 2026 (archival).*)  
  Contrastive pairs in 5% of training blocks (0.11% of tokens) break the free-generation behavioral bottleneck in small language models, outperforming 5× larger vanilla models on bias and sycophancy via format enablement rather than new factual storage.  
  [Code & Paper](https://github.com/Brsanch/contrastive-pretraining)

---

### Software Packages

| Package | Description |
|---------|-------------|
| [CertBounds](https://brsanch.github.io/certbounds/) | Machine-checked $[[n, k, d]]_q$ quantum error-correcting code bounds, with SAT/LRAT and Lean 4 certificates. [Code](https://github.com/Brsanch/certbounds) · DOI [10.5281/zenodo.24740085](https://doi.org/10.5281/zenodo.24740085) |
| [noethersolve](https://pypi.org/project/noethersolve/) | Verified computational calculators, conservation-law checks, and consistency-based claim verification for AI agents (MCP and CLI). |
| [rho-eval](https://pypi.org/project/rho-eval/) | Behavioral auditing and shortcut-detection toolkit for language models across 8 behavioral dimensions using offline confidence probes. |
