# Sheet 0 — Scope and Acknowledgment
> Translating vocabulary, respecting working silicon
>
> Created: 2025-02-02 · Revised: 2026-11-29

---

## Separating the Equations From the Folklore

Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, and Polosukhin (2017) solved a real systems bottleneck: replacing sequential recurrent bottlenecks (`RNN`/`LSTM`) with parallelizable matrix projections, scaled dot-product relevance simplexes, and residual bypass highways. The architecture works.

Their prose labels—*"attention," "self-attention," "learning," "optimization"*—were standard ML shorthand. Inside a closed community reading the equations directly, shorthand is harmless. Released across `CVE-2017-LLM` into academic, corporate, and public discourse, those nouns were read literally:
- Matrix dot products normalized onto a `1.0` simplex became *"the model paying attention."*
- Parallel projection slices summing without provenance into one residual vector became *"specialist heads with cognitive roles."*
- Stepping parameters opposite a loss gradient (`−α∇L`) became *"learning and understanding."*

These four sheets keep every equation of the 2017 blueprint (plus the modern decoder-only delta in Sheet 4) and replace the anthropomorphic nouns with the classical mechanics, signal-engineering, and statistical-physics terms that actually describe what the floats do:

- **Sheet 1:** Forward-pass matrix operations (`Q, K, V`, simplex allocation, Kirchhoff residual sums).
- **Sheet 2:** Backward carving (`Loss = H + D_KL`, Noether raise-only gradients, chain-rule credit smearing, `GAA`, variance control).
- **Sheet 3:** Causal masking (`-∞` arithmetic enforcing the `1D` arrow of sequence continuation).
- **Sheet 4:** Modern decoder-only stack (`RoPE` phase coordinates vs. carved `N-1` discount policy, exact `KV` caching vs. simplex dilution, pre-norm `RMSNorm` Jacobian damping, `SwiGLU`).

---

**Translation Principle:** *Describe what the matrices compute, never what an observer imagines they mean.*
