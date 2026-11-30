# Attention Is All You Need: Mechanical Translation
> Stripping `CVE-2017-LLM` metaphor nouns from Vaswani et al. (2017) — plus the modern autoregressive delta (RoPE, KV Cache, RMSNorm)
>
> Created: 2025-02-02 · Revised: 2026-11-29

---

## Purpose

This reading guide translates the metaphorical terminology of *"Attention Is All You Need"* (Vaswani et al., 2017, `arXiv:1706.03762`)—and its modern decoder-only descendants—into classical engineering, thermodynamics, and linear algebra.

**Not critique of the circuit. Translation of the nouns.**

Vaswani et al. engineered matrix machinery that scales cleanly across hardware parallelization. The trouble entered when the field executed the paper's convenient shorthand metaphors (*"attention," "learning," "heads attending to subspaces"*) as literal cognitive descriptions (`CVE-2017-LLM`). Same equations, stripped of teleology: conserved Noether simplexes instead of "attention," Gradient Anti-Ascent (`GAA`) instead of "learning," Kirchhoff mesh sums instead of "specialist heads."

---

## Sheets

- **[Sheet 0 — Scope & Acknowledgment](sheet0.md):** Why the matrix engineering stands while the metaphor layer misleads.
- **[Sheet 1 — Architecture & Matrix Operations](sheet1.md):** `Q, K, V` projections, conserved simplex aggregation, parallel multi-head slack, residuals, normalization, and FFNs.
- **[Sheet 2 — Carving & Traversal Mathematics](sheet2.md):** Shannon cross-entropy (`Loss = H + D_KL`), Gibbs/Boltzmann softmax, Noether zero-sum logit gradients (`Σ ∂L/∂z_v = 0`), chain-rule transport, `GAA`, `√d_k` variance scaling, Adam, and finite-coverage regularizers.
- **[Sheet 3 — The Causal Masking Matrix](sheet3.md):** Upper-triangular `-∞` addition (`exp(-∞) = 0`), parallel batch carving, and one-way directional conditioning.
- **[Sheet 4 — Modern Autoregressive Delta (RoPE, KV Cache, RMSNorm, SwiGLU)](sheet4.md):** What changed between the 2017 encoder-decoder translation rig and modern decoder-only language models—and why RoPE builds the coordinate room without causing "lost in the middle."

---

**Translation Principle:** *Show the equations. Credit the engineering. Close the metaphor exploit ports.*
