# Notation — Logical, Informational, and Matrix Foundations
> Complete symbol, unit, and identity reference across logic, information theory, and statistical mechanics
>
> Created: 2026-11-30 · Revised: 2026-11-30

---

## 1. Three Co-Extensive Notation Systems, One Mechanism

Autoregressive sequence machines sit at the intersection of digital logic, communication theory, and statistical physics. Confusion enters whenever symbols from one column are read as physical claims inside another (see [Entropy](entropy.md), [Shoulders](shoulders.md)):

1. **Logical / Constraint Form (Peirce, Sheffer, Popper):** Rules out conflict; passes survivors (`RIGHT(x) ≈ ¬WRONG(x, C)`).
2. **Panel / Wire Form (Shannon, Jaynes, Kolmogorov, Rissanen):** Observer bookkeeping of surprise, coverage, and exclusion on the external wire (`nats` and `bits`).
3. **World / Mesh Form (Boltzmann, Gibbs, Noether, Kirchhoff, Lyapunov):** Internal float-matrix state evolution across relative energy walls (`E_θ + ΔE_pos`) between conserved `1.0` simplexes.

All three describe the same process from their respective boundaries.

---

## 2. Units and Scales (Strict Type Discipline)

Never mix apparatus grid counts with signal or energy units:

| Unit / Symbol | Definition & Scale | Valid Surface |
|---------------|--------------------|---------------|
| **`nat`** (`ln`) | Natural-logarithm unit of Shannon surprise, entropy, and exclusion (`-ln P`). Native calculus scale of softmax and `GAA` (`d/dz ln z = 1/z`). | Wire / Panel ledger **and** relative Boltzmann cost medium inside `θ` (at `T = 1`, `ΔE = 1 nat` shifts odds by factor `e ≈ 2.718`). |
| **`bit` / `Shannon` (`Sh`)** | Base-2 unit of discrete specification (`-log_2 P`). Exact conversion: `1 bit = ln 2 nats ≈ 0.6931 nats`; `1 nat = 1 / ln 2 bits ≈ 1.4427 bits`. | External wire encoding, file/kernel byte length (`336 Sh = 42 bytes × 8`), MDL / `K(x)` panel accounting. (`θ` stores continuous `nats` of cost pressure, never bit-addressed rows.) |
| **`Lana` (`L`)** | Operational link-budget handle (`dB`-style ratio): `1 L ≈ 1%` relative odds shift (`Δ(ΔE_pos) ≈ 0.01 nats` at `T = 1`) supplied by context positioning against base `E_θ` gravity. | Inference positioning engineering where open-corpus `H(P_D)` is unmeasured (see [Positioning](../engineering/positioning.md)). |
| **`token`, `d`, `L`, `\|θ\|`** | **Apparatus units:** BPE subword grid pieces, vector width, layer hop count, float count. | Hardware memory bandwidth, compute FLOPs, and structural hop limits. **Never a measure of information.** |

---

## 3. Logical and Constraint Notation

| Symbol | Meaning |
|--------|---------|
| `x` | Candidate continuation or trajectory step under evaluation. |
| `C` | Active constraint regime. Backward pass: `C = corpus` (confirmation canon). Forward pass: `C = θ` (frozen parameter topology). |
| `WRONG(x, C)` | Conflict predicate firing when `x` violates constraint regime `C` (manifesting continuously in `GAA` as Shannon surprise `-ln P_θ`). |
| `¬` | Logical negation / exclusion. By **Peirce (1880)** and **Sheffer (1913)**, universal single-operator completeness requires negation (`NOR` / `NAND`); purely positive operators (`AND`, `OR`) are logically incomplete. |
| `RIGHT(x) ≈ ¬WRONG(x, C)` | **The Flip:** apparent correctness is the un-eliminated survivor residue after violations of `C` are walled off (`≈` marks finite coverage and `SCS != ACSC`). |
| `!wrong` | Popperian epistemic rank: a falsifiable model or continuation that has survived contact so far without claiming final truth. |
| `C_model` | Isomorphic model of a target system's active constraint structure required for regulation (**Conant–Ashby Good Regulator Theorem**, 1970). |
| `null` | Explicit abstention / non-emission state. Present in physical walks and Layer-7 gates; **absent inside `θ`** due to `1.0` simplex normalization (`ansurance`). |

---

## 4. Sequence, Vocabulary, and Indicator Notation

- **`V` (`|V_nom|`):** Nominal discrete token vocabulary produced by the BPE tokenizer prior to Layer `0`.
- **`X_{1:n} = (x_1, x_2, ..., x_n)`:** Ordered token sequence of length `n`, with `x_t ∈ V`.
- **`X_<t = (x_1, ..., x_{t-1})`:** Visible causal prefix prior to resolving position `t` (at `t = 1`, `X_<1` is empty or `<BOS>`).
- **`N - 1`:** Immediate frontier slot (`x_{t-1}` when predicting `x_t`) - the highest-confirmation positional offset in `CSC`.
- **`V_live(X_<t) ⊆ V` (`|V_live(X_<t)|`):** Subset of valid surviving continuations at step `t` permitted by an explicit task rule `P_rule`.
- **`1_{v = y}`:** Indicator function returning `1` when candidate token `v` equals target token `y`, and `0` otherwise.

**Autoregressive Factorization** (exact chain rule of probability, stripped of global terms; see [Local/Global Gap](local_global.md)):

```text
P(X_{1:n}) = ∏_{t=1}^n P(x_t | X_<t)
```

---

## 5. Information-Theoretic Ledger (Panel Column — Shannon & Jaynes)

All functionals below use the natural logarithm `ln` (**nats**):

- **`P_D(X_t | X_<t)`:** Empirical corpus confirmation distribution.
- **`P_rule(X_t | X_<t)`:** Ideal task/grammar distribution supported on `V_live(X_<t)`.
- **`P_θ(X_t | X_<t)`:** Model readout distribution on the `|V|` simplex under fixed parameters `θ`.

### Core Functionals and Bounds

```text
Step Surprise (Sample Loss) :  ℓ(θ; X_<t, y) = -ln P_θ(y | X_<t)
Shannon Entropy             :  H(P) = -Σ_{v ∈ V} P(v) ln P(v)
KL Divergence (Gibbs ≥ 0)   :  D_KL(P_D ‖ P_θ) = Σ_{v ∈ V} P_D(v) ln [ P_D(v) / P_θ(v) ] ≥ 0
Cross-Entropy Decomposition :  Loss(θ) = E_{P_D}[ℓ] = H(P_D) + D_KL(P_D ‖ P_θ)
Conditional Mutual Info     :  I(X_t; X_{t-1} | X_<t-1) = H(X_t | X_<t-1) - H(X_t | X_<t)
Data Processing Inequality  :  X -> Y -> Z  ⟹  I(X; Z) ≤ I(X; Y)
```

### The Elimination Ledger (See [Measurement](measurement.md))

```text
Freedom(t)          = H(P_θ(X_t | X_<t))                       [remaining output spread, nats]
Elimination_nom(t)  = ln|V_nom| - Freedom(t)                   [exclusion from raw alphabet]
Elimination_live(t) = ln|V_live(X_<t)| - Freedom(t)            [gauge against valid rule survivors]
HardElim(t)         = ln|V_nom| - ln|V_live(X_<t)|             [exact exclusion required by rule]
δElimination(t)     = I(X_t; X_{t-1} | X_<t-1)                 [resolving mass carried by N-1]
```

**Exact Offset Identity:**

```text
Elimination_live(t) - Elimination_nom(t) = -HardElim(t)
```

**Asymptotic Effective Sample Count** (under finite-coverage multinomial over-elimination `Elim_live(t) > 0`):

```text
N_eff(t) ≈ (|V_live(X_<t)| - 1) / (2 · Elim_live(t))
```

---

## 6. Matrix, Simplex, and Dynamical Notation (World Column)

### State Spaces and Operators

- **`R^d`, `R^{t × d}`:** Real vector space of residual width `d` and sequence matrix across `t` positions.
- **`h_l(t) ∈ R^d`:** Residual stream state at layer `l ∈ {0, 1, ..., L}` and sequence index `t`.
- **`X @ W` / `Q · K`:** Matrix multiplication and inner (dot) product (`Q_t · K_i = Σ_{m=1}^{d_k} q_{t,m} k_{i,m}`).
- **`a ⊙ b`:** Elementwise (Hadamard) product (used in `RMSNorm` affine scaling `γ` and `SwiGLU` gating).
- **`‖x‖_2`:** Euclidean L2 vector norm (`√(Σ_m x_m^2)`).
- **`RMSNorm(x)`:** `γ ⊙ x / √((1/d) Σ_{m=1}^d x_m^2 + ε)`; backward Jacobian scales as `O(1 / ‖x‖_2)`.
- **`R_{m - n}` (`RoPE`):** Block-diagonal `2 × 2` orthogonal planar rotation matrices (`R_m^T R_n = R_{n - m}`) injecting relative offset `m - n` into `(R_m q)^T (R_n k)`.

### Conserved Input Simplex and Causal Mask (See [Attention](attention.md))

Causal mask matrix `M_{t, j} = 0` for `j ≤ t` and `-∞` for `j > t` (`exp(-∞) = 0`):

```text
s_{t, i} = (Q_t · K_i) / √d_k + M_{t, i}
w_{t, i} = exp(s_{t, i}) / Σ_{j=1}^t exp(s_{t, j}),       Σ_{i=1}^t w_{t, i} = 1.0
u_t      = Σ_{i=1}^t w_{t, i} V_i                         [Attention Graining collapse]
```

### Boltzmann Readout Simplex and `Ansurance` (See [Architecture](architecture.md))

Final readout logits `z_v = (W_unembed h_L(t))_v` define internal relative energies `E_v = -z_v`, decomposed functionally into base topology cost `E_θ(v)` and context-induced shift `ΔE_pos(v; X_<t)` at temperature `T > 0` (`1/T = ∂S/∂E`):

```text
Z(X_<t, T)     = Σ_{u ∈ V} exp( -[ E_θ(u) + ΔE_pos(u; X_<t) ] / T )
P_θ(v | X_<t)  = exp( -[ E_θ(v) + ΔE_pos(v; X_<t) ] / T ) / Z(X_<t, T),     Σ_{v ∈ V} P_θ(v | X_<t) = 1.0
```

### Noether Zero-Sum Gradient & Raise-Only `GAA` (See [The Flip](flip.md), [Carving](carving.md))

Invariance of `softmax(z + c·1) = softmax(z)` under uniform constant shifts `c ∈ R` locks the logit gradient sum to exact zero on every step:

```text
∂ℓ / ∂z_v = P_θ(v | X_<t) - 1_{v = y},         Σ_{v ∈ V} (∂ℓ / ∂z_v) = 0
```

- For every non-target `v != y`: `∂ℓ/∂z_v = +P_θ(v) > 0`.
- **Gradient Anti-Ascent (`GAA`):** `θ(k + 1) = θ(k) - α ∇_θ L(θ(k))` steps opposite `∇_θ L`, lowering offending logits `z_v` (`= raising relative energy E_v = -z_v`), while `P_θ(y) - 1` serves strictly as the conservation normalizer.
- **Kirchhoff *Summensatz* on residuals:** `h_l = h_{l-1} + Σ_{h=1}^H Head_{l,h}(h_{l-1}) + FFN_l(...)` sums parallel branches and backward gradients (`∇_θ L = Σ_batch ∇_θ ℓ`) without provenance tags.

### Trajectory Divergence Horizon (Poincaré & Lyapunov; See [Graining](graining.md))

For effective per-step divergence exponent `λ > 0`, initial perturbation `Δ_0`, and tolerance ceiling `Δ_tol`:

```text
Δ(t) ≈ Δ_0 e^{λ t}    ⟹    t_horizon ≈ (1 / λ) ln(Δ_tol / Δ_0)
```

 *(Note: `Δ_tol > Δ_0`, so `ln(Δ_tol / Δ_0) > 0`: finer single-step precision shrinks `Δ_0` and buys only logarithmic extra horizon against exponential trajectory separation - forcing discrete token graining and external Layer-7 restoration gates.)*

---

## Status

`!wrong`
