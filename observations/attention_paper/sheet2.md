# Sheet 2 — Carving and Traversal Mathematics
> Shannon cross-entropy decomposition, raise-only logit gradients, variance scaling, Adam, and regularization
>
> Created: 2026-02-02 · Revised: 2026-11-29

---

## 1. Cross-Entropy Loss (`Loss = H(P_D) + D_KL`)

At each sequence position, the forward pass outputs raw energies `E_v = -z_v` over `|V|`, normalized via softmax to `P_θ(v | context)`. For corpus target token `y`, step loss is negative log-probability in nats:

```text
ℓ(θ; context, y) = -ln P_θ(y | context)
```

Averaged over the corpus distribution `P_D`, cross-entropy splits into two exact Shannon terms:

```text
Loss(θ) = H(P_D) + D_KL(P_D ‖ P_θ)
```

- **`H(P_D)`:** Irreducible continuation freedom of the corpus itself (the floor).
- **`D_KL(P_D ‖ P_θ) ≥ 0`:** Model pricing error above the floor. Single-batch loss fluctuates noisily around `H(P_D)` due to sampling skew; closing the ledger requires comparing predictive entropy against `ln|V_live|` (`Elim_live`).

---

## 2. Softmax Shift-Invariance and Raise-Only Gradients (Noether)

Differentiating `ℓ = -ln softmax(z)_y` with respect to every vocabulary logit `z_v` yields:

```text
∂ℓ / ∂z_v = P_θ(v) - 1_{v = y},        Σ_{v ∈ V} (∂ℓ / ∂z_v) = 0
```

Because `softmax(z + c·1) = softmax(z)` is invariant to uniform constant shifts, **Noether's theorem locks the step-wise logit gradient sum to zero**:
- Every non-target token (`v != y`) receives a positive gradient `+P_θ(v)`, so `GAA` (`-α∇ℓ`) **raises its relative energy cost**.
- The target token's negative term `P_θ(y) - 1` is strictly the conservation normalizer of the positive pushes on its competitors—never an absolute floor being lowered.
- Across corpus contexts where multiple continuations are valid (`8♠` vs. `9♠`), per-step pulls on individual valid survivors cancel into a flat uniform plateau (`Elim_live → 0`), while pushes against rule violations accumulate coherently into steep exclusion walls.

---

## 3. Backpropagation and `GAA`

Backpropagation is mechanical application of the multivariable chain rule backward across the `L`-layer computation graph:

```text
∂ℓ / ∂W_l = (∂ℓ / ∂h_L) · (∂h_L / ∂h_{L-1}) ··· (∂h_l / ∂W_l)
```

Every parameter update sums contributions from every fired surprise across the batch. Because sums carry zero provenance (Kirchhoff), no weight stores a record of *which* corpus example moved it. **Gradient Anti-Ascent (`GAA`)** steps opposite `∇_θ L`, moving `θ` away from configurations that priced corpus continuations as surprising.

---

## 4. Why Dot Products Divide by `√d_k`

If query and key coordinates have zero mean and unit variance, their dot product `Q_i · K_j = Σ_{m=0}^{d_k-1} q_m k_m` has variance `d_k`. At large `d_k`, unscaled dot products grow large in magnitude, driving `softmax(scores)` into hard one-hot saturation (`w ≈ 1.0` on one token, `0.0` elsewhere) where the softmax Jacobian vanishes (`∂w/∂s ≈ w(1 - w) → 0`), starving `GAA` of backward signal. Dividing by `√d_k` restores unit score variance so backward gradients flow.

---

## 5. Adam and Learning-Rate Schedules (Preconditioned `GAA`)

Adam (`β_1, β_2, ε`) does not alter the elimination operator; it preconditions step sizes per coordinate using an exponential moving average of first moments (`m_t`, smoothing high-variance sample noise) divided by root second moments (`√v_t`, normalizing step scale across coordinates with disparate gradient magnitudes), paired with warmup + decay schedules so early steps on random `θ(0)` do not overshoot before coarse walls form.

---

## 6. Dropout and Label Smoothing (Translated Without Acquisition Myths)

- **Dropout:** Zeroes random activation coordinates (`p_drop`) during backward-attached passes and rescales by `1/(1 - p_drop)`, penalizing narrow single-channel bottlenecks and spreading exclusion walls redundantly across the Kirchhoff mesh.
- **Label Smoothing (`ε_ls`):** Replaces hard one-hot targets (`1.0` on `y`, `0` elsewhere) with `1 - ε_ls` on `y` and `ε_ls / (|V| - 1)` across competitors. Mechanically, this **caps maximum exclusion height** (`ΔE_max ≈ ln[(1 - ε_ls)(|V| - 1) / ε_ls]`), curbing finite-coverage over-elimination (`Elim_live > 0`) when sample counts per prefix are sparse—at the deliberate cost of slight floor leakage on deterministic `|V_live| = 1` positions.

---

## 7. Inference (`Δθ = 0`) and Beam Search

Detaching the backward loop freezes `θ`. Autoregressive traversal evaluates `P_θ(· | sequence)`, reshapes the offer via temperature `T` if configured, stamps out one token (Sampling Graining), and refeeds that realization at `N-1`. **Beam search** (`width = k`) is an external Layer-7 wrapper keeping `k` parallel committed prefixes alive at `k×` forward compute—a tiny slice of the intractable `|V|^n` tree.
