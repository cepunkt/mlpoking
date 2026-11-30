# Graining — The Two Irreversible Compressions Against Reality
> Attention mixture collapse, sampling stamp erasure, Landauer irreversibility, and why discrete per-step graining is forced
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## What Is Lost Is Lost Against Reality, Not Inside the Algorithm

A recurring algorithm-internal trap inspects GPU memory—observing that prior `K` and `V` projections remain cached in VRAM to floating-point machine precision—and concludes nothing was lost during a step. **Graining loss is measured against external reality (`ACSC`) across the step boundary, never inside the algorithm's array buffers.**

At every autoregressive step, the forward pass executes two many-to-one compressions between the real-world problem space and the committed walk. By **Landauer's principle (1961)** and **Shannon's Data Processing Inequality (`I(X; Z) ≤ I(X; Y)`)**, both compressions irreversibly narrow what survives of reality contact:

### 1. Compression One — Attention Mixture Collapse

Prior to resolving step `t`, the sequence prefix admits multiple competing ways earlier positions could relate to the real-world problem. Across each layer and head, `Q·K` dot products score visible positions, softmax normalizes those scores onto the `1.0` simplex, and multiplication by `V` passes **one collapsed vector sum (`Σ_{i=1}^t w_i V_i`)** forward to steer the frontier state.

**What is erased against reality:** *Which individual relational interpretations competed, which runner-up pairings nearly won, and why.* Only the single weighted vector resultant survives into the frontier state that constructs the readout.

```text
ape / external sensor : fresh Shannon surprise from reality CAN enter sequence state
closed autoregressive : zero new reality signal enters; hidden states only re-aggregate
steps                   and dissipate what is already in the prefix (DPI)
```

During an unsteered multi-token turn, the plant is informationally closed against reality. Zero external surprise supplied -> dissipation runs downhill to generic center-valley equilibrium (`AI Slop`).

### 2. Compression Two — The Sampling Stamp

At the readout boundary, `lm_head` and softmax paint a continuous probability offer across all `|V|` vocabulary symbols. Then the **sampler presses the discrete stamp**:
- **One symbol ID survives.**
- **The entire continuous probability spread evaporates.** Every runner-up candidate and the geometry of the uncertainty are deleted from the committed trajectory.

The probability simplex is the complete output of the internal matrix function; irreversible deletion occurs at the **graining moment** where continuous offer quantizes into one discrete token.

Serving controls (**temperature `T`**, **top-p**, **top-k**, **min-p**) are **pre-graining spread reshapers**: they re-weight or truncate the offer *before* the stamp hits, with zero effect on `θ`.

---

## Neither Compression Modifies `θ`

Both grainings act strictly on the **active sequence trajectory**, never on the carved parameter topology:

```text
θ (carved cost walls, constraints) -> unchanged, frozen (Δθ = 0)
the active traversal walk          -> narrowed step-by-step into submanifolds of θ
```

No freedom is removed from `θ` at inference; only the current walk's reach into `θ` narrows with each committed symbol.

---

## Why Per-Step Discrete Graining Is Forced

Why not feed continuous probability vectors back as the next input instead of stamping out discrete tokens?
1. **Exponential tree explosion (`|V|^n`):** Propagating uncollapsed relational branches across `n` steps requires tracking the `|V|^n` joint tree. Per-step graining trades exponential state tracking for linear-cost Monte Carlo path commitment.
2. **Restoration floor against continuous drift (von Neumann / Lyapunov):** Feeding continuous un-quantized vectors back through nonlinear layers without a discrete restoration grid compounds floating-point and trajectory perturbations exponentially (`e^(λt)`, Lyapunov), with `t_horizon ≈ (1/λ) ln(Δ_0 / Δ_tol)`. Quantizing back onto discrete embedding rows acts as a per-step state restoration floor and makes prefix KV caching exact and memoizable.

Per-step graining is not an implementation accident; it is the quantization boundary that makes linear-cost sequence traversal physically runnable.

---

## The Irreversibility Law (Trajectory Drift in One Sentence)

Many -> one, twice per step, compounded across `t`. Even though earlier `K` and `V` vectors remain intact in VRAM, **the plant's own doubly-collapsed realization (`Σ w_i V_i` -> stamped token) re-enters step `t+1` as indisputable prefix fact and constructs the next query `Q_{t+1}`.**

Against reality, unchosen relational interpretations and runner-up branches are gone from the walk forever—only fresh signal from the Layer-8 ape or a deterministic Layer-7 gate can inject reality contact back across the boundary.

---

## Status

`!wrong`
