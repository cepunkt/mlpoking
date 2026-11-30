# Sheet 4 — Modern Autoregressive Delta: RoPE, KV Cache, RMSNorm, and SwiGLU
> What changed between Vaswani et al. (2017) and contemporary decoder-only transformers—and why the physics stayed identical
>
> Created: 2026-11-29 · Revised: 2026-11-30

---

## 1. Decoder-Only Unification (Prefix and Generation Share One Simplex)

Vaswani et al. (2017) built an encoder-decoder translation machine. Modern autoregressive language models drop the encoder and cross-attention completely: system instructions, documents, tool outputs, and model-generated tokens all inhabit **one causally masked decoder sequence**.

- **Gain:** Every prefix chunk conditions downstream continuation directly through the same `W_Q, W_K, W_V` projections (`ΔE_pos`).
- **Cost:** Operator instructions and model-generated self-refeed compete inside the **exact same conserved `1.0` simplex** on every step (see [Attention](../../foundation/attention.md)).

---

## 2. Rotary Position Embedding (`RoPE`, Su et al. 2021) vs. Additive Sinusoids

Vaswani et al. added a static sinusoidal vector `PE(pos)` once at Layer 0, mixing position coordinates directly into content embeddings and letting deep layers wash absolute offsets out.

Modern stacks replace additive `PE` with **RoPE**, applying block-diagonal `2 × 2` planar rotations `R(pos, θ_i)` to `Q` and `K` **inside every attention layer** across a geometric bank of frequencies `θ_i = base^{-2i / d_k}` (e.g., `base = 10,000` to `1,000,000`):

```text
[ q'_{2i}   ]   [ cos(m θ_i)  -sin(m θ_i) ] [ q_{2i}   ]
[ q'_{2i+1} ] = [ sin(m θ_i)   cos(m θ_i) ] [ q_{2i+1} ]
```

Because planar rotations are orthogonal (`R_m^T R_n = R_{n - m}`), the inner product between query position `m` and key position `n` depends **strictly on relative offset `m - n`** while leaving `V` vectors unrotated:

```text
(R_m q)^T (R_n k) = q^T R_{n - m} k
```

### Closing the "RoPE Causes Decay" Myth

A widespread misreading blames RoPE's multi-frequency phase interference for attention fading over distance ("lost in the middle"). Mechanically:
1. **RoPE only builds the relative-offset coordinate room:** High-frequency coordinate pairs resolve sharp local offsets (`N - 1`, clause order); low-frequency pairs remain nearly aligned across tens of thousands of tokens. Any head can carve `W_Q, W_K` into low-frequency pairs to place `0.999` of its simplex budget at arbitrary confirmed distance.
2. **Recency discounting is carved policy, not hardware decay:** Because human records (`CSC`) exercise `N - 1` adjacency on every single token while long-range dependencies are sparse, `GAA` carves `θ` to spend heavily on `N - 1`, park idle small-`t` budget on position-`0` preamble sinks, and discount the middle (see [Position](../../foundation/position.md)).
3. **Why unconfirmed length extensions break:** Driving sequence length `t` past the maximum length exercised during carving rotates low-frequency pairs into relative phase angles `R_{n - m}` that never received `GAA` exclusion pressure—entering un-walled territory where simplex allocation collapses.

---

## 3. Exact Prefix KV Caching and Grouped-Query Slack (`GQA`)

Because causal masking forbids earlier tokens `j ≤ t` from depending on future tokens `> t`, their projected `K_j` and `V_j` tensors never change as generation advances. Serving engines cache `[K_1..t, V_1..t]` in VRAM (often sharing `K, V` projections across small groups of query heads via **Grouped-Query Attention, `GQA`**, to trim memory-bandwidth bottlenecks) and compute only the new frontier row `Q_{t+1}`:
- **Exactness:** Cached forward passes match full prefix recomputation to IEEE floating-point precision, anchored at each step by discrete token graining.
- **Diagnostic consequence:** Nothing ever "decays" in the KV cache. Every long-context failure inside the confirmed window is **simplex outbidding across a growing denominator `t`**, never storage loss.

---

## 4. Pre-Norm `RMSNorm` (Backward Jacobian Damping) and `SwiGLU`

Modern stacks make two additional structural swaps in every block:

1. **Pre-Norm `RMSNorm` (`h + Sublayer(RMSNorm(h))`):**
   - Moving normalization from *after* the residual sum (2017 Post-Norm) to *before* each sub-layer leaves the main residual stream completely un-normalized from Layer `0` to `final_norm`—a clean identity highway for backward gradients.
   - Dropping mean-centering leaves root-mean-square scaling: `RMSNorm(x) = γ ⊙ x / √(mean(x^2) + ε)`.
   - **Backward damping side effect:** The Jacobian `∂RMSNorm(x)/∂x` scales roughly as `1 / ‖x‖_2`. When irreducible Regime-B error fires persistent zero-mean gradients (see [Carving](../../foundation/carving.md)), inflating the norm of a few isolated residual dimensions automatically damps localized backward gradient shocks—creating the **residual magnitude sinks** interpretability papers mistake for organs (see [Sinks](../sinks.md)).
2. **Gated Bilinear FFN (`SwiGLU`):**
   Replaces `ReLU(x W_1) W_2` with `(Swish(x W_gate) ⊙ (x W_up)) W_down`—elementwise multiplicative gating across smooth activations, eliminating dead-ReLU zero-gradient zones while keeping the FFN a sum of per-position rank-1 addends.
