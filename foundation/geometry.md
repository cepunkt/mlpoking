# Geometry — Geodesic Manifolds, Non-Linear Folding, and Euclidean Shadows
> Why nothing in the forward pass computes Euclidean distance, the three mathematical floors, and how to read substrate shadows honestly
>
> Created: 2026-12-15

---

## 1. Nothing in the Forward Pass Computes Euclidean Distance

A persistent category error in machine-learning interpretability treats intermediate hidden vectors `h_l ∈ R^d` and weight rows as points in a Euclidean metric space—searching for nearest neighbors (`‖a - b‖_2`), linear sparse-autoencoder dictionary atoms, or flat vector-offset arithmetic (`a - b + c`).

At run time (`Δθ = 0`), **not a single operator in an autoregressive transformer computes or minimizes Euclidean distance**. Every step resolves **two conserved `1.0` probability simplex allocations** locked by Noether shift symmetry (`softmax(s + c · 1) = softmax(s)`):

1. **The Input / Context Simplex (`Σ_{j=0}^t w_{t,j} = 1.0`):** Collapses variable-length causal history `[0 .. t]` into one weighted value mixture `u_t = Σ_{j=0}^t w_{t,j} V_j` (see [Attention](attention.md)).
2. **The Output / Continuation Simplex (`Σ_{v ∈ V} P_θ(v | X_<t) = 1.0`):** Converts unembedding logit energies `z_v = -E_v` into a normalized Boltzmann survivor distribution `P_θ(v) = exp(z_v / T) / Z` (see [Architecture](architecture.md), [Entropy](entropy.md)).

---

## 2. The Three Mathematical Floors

Keeping measurements coherent requires separating the intrinsic state space from the non-linear gears that fold into it and the flat coordinate shadows left on the float arrays:

| Floor | Mathematical Object | Invariances (What Changes Nothing) | Role in the Mechanism |
|-------|---------------------|------------------------------------|-----------------------|
| **1. Intrinsic Geodesic & Simplex Manifold** | Conserved `1.0` probability simplexes (`Δ^{t-1}`, `Δ^{\|V\|-1}`) measured under Shannon / Fisher-Rao / `D_KL` divergence (`nats`) | Orthogonal rotations of `R^d`, positive radial scaling `c · h` prior to normalization, uniform logit shifts `z + c · 1` | **The actual stored exclusion process.** Solves the two `1.0` simplex allocations forward; `GAA` raises relative energy walls directly against simplex surprise `-ln P_θ(y)` backward. |
| **2. Non-Linear Folding & Tangent Lenses** | Many-to-one curved operators (`LayerNorm` / `RMSNorm`, `softmax(QK^T / √d_k)`, `GELU` / `SwiGLU`, `softmax(z)`) and local step Jacobians `J(θ)` | Dependent on local operating point (`1 / ‖x‖_2` shell radius, `w_i(1 - w_i)` simplex saturation) | **The active transmission gears.** Fold flat vector highways onto valid `1.0` simplex offers forward, and gate/scale error currents backward. |
| **3. Euclidean Observer Shadows** | Flat `R^d` and `R^{\|V\| × d}` coordinate snapshots (`‖h_l‖_2`, pairwise `cos`, Euclidean `L2`, `SVD` singular values `σ_i`, participation ratios `PR`) | Rigid orthogonal rotations only *(breaks under radial scaling, coordinate shear, or non-linear bending)* | **External substrate diagnostics—never executed as distance checks by the forward pass.** Report linear throat occupancy, readout nozzle packing, and backward Jacobian damping. |

Between discrete token IDs on input and `P_θ` on output, the float matrices execute **non-linear folding**:
1. **Shell projection (`LayerNorm` / `RMSNorm`):** Maps `x ∈ R^d \ {0}` onto a normalized `(d - 1)`-shell (or `(d - 2)`-shell after mean subtraction), **erasing radial Euclidean magnitude `‖x‖_2` completely on the forward pass**. Two vectors `h` and `20 · h` separated by large Euclidean `L2` distance produce bit-identical normalized outputs.
2. **Bilinear and half-space folding (`softmax(QK^T / √d_k) V` and `GELU` / `SwiGLU` FFNs):** Pinch, rotate, and fold trajectories across `L` sequential hops so prefixes sharing a valid survivor set `V_live` land on the un-excluded side of `W_unembed` hyperplanes (`z_live ≫ z_invalid`).
3. **Shift-invariant readout (`softmax(W_unembed Norm_f(h_L))`):** Erases the `1`-dimensional common-mode direction `z + c · 1` while exponentiating relative inner-product margins into simplex probabilities.

Because an entire equivalence class of distinct Euclidean vector arrangements collapses onto the **identical Floor-1 output simplex `P_θ`**, behavioral and exclusion claims live strictly on Floor 1 (`nats`).

---

## 3. Reading Euclidean Shadows Honestly

Calling `‖h_l‖_2`, pairwise cosines, and `SVD` effective rank `d_eff` **Euclidean shadows** does not make them fake numbers. They are exact measurements of the hardware float substrate—provided they are read for the physical boundaries they actually govern rather than promoted into semantic organs:

- **Radial norm `‖h_l‖_2` governs *backward* Jacobian damping and *norm-topology* stacking, never forward salience:**
  - *Backward surge damping:* While `LayerNorm` / `RMSNorm` erases `‖x‖_2` going forward, its backward Jacobian scales as `O(1 / ‖x‖_2)`. On irreducible-entropy slots (Regime B; see [Carving](carving.md)) where mutually cancelling target surprises fire perpetually, inflating `‖h_l‖_2` damps backward gradient shocks before they destabilize upstream weights. Treating a high-norm damper channel as a causal "feature circuit" or "hallucination neuron" inverts a backward hydraulic surge basin into a forward intentional organ (see [Sinks](../observations/sinks.md)).
  - *Norm-topology sign inversion (`Pre-Norm` vs. `Post-Sublayer RMSNorm`):* Under pure `Pre-Norm` (`h_l = h_{l-1} + Sublayer(Norm(h_{l-1}))`), off-manifold walks lose constructive alignment across un-normalized branches and drop `‖h_L‖_2`. Under `Post-Sublayer RMSNorm` (`h_l = h_{l-1} + PostNorm(Sublayer(PreNorm(h_{l-1})))`), every sublayer addend is re-normalized *before* residual addition: orthogonal multi-hop turns keep `‖h_L‖_2` compact, whereas collinear post-training template slides stack fixed-norm vectors in phase (`cos(Δh_l, h_{l-1}) > 0`), inflating `‖h_L‖_2` and **inverting** naive Euclidean step ratios `‖Δh_L‖_2 / ‖h_L‖_2` (see [Normalization Topologies & Euclidean Traps](../engineering/euclidean_traps.md)).
- **`SVD` effective rank `d_eff` measures *flat bounding-box occupancy*, not intrinsic manifold dimension:**
  `SVD` fits orthogonal flat hyperplanes around centered activation clouds. A `1`-dimensional cyclic ring (`S¹`) occupies `2` flat Euclidean dimensions; a curved low-dimensional ribbon spans many more. Comparing `d_eff` against width `d` diagnoses whether the linear matrix throat is **cramped** (forcing unrelated survivor cones to collide) or **over-wide** (`d ≫ d_eff`, stranding `d - d_eff` un-fenced orthogonal null-space directions where perturbations and `K(x) ≈ |x|` singletons lodge; see [Decomposed Stack](../engineering/decomposed_stack.md)).
- **Embedding and unembedding cosines measure *linear readout nozzle packing*:**
  At the final linear projection `z = W_unembed h̃`, separating `S` mutually exclusive coarse equivalence classes equally in inner-product space packs their row centroids toward a regular `(S - 1)`-simplex (`cos ≈ -1 / (S - 1)`). Those angles record the footprint of exclusion walls at the `W_unembed` nozzle, not Euclidean nearest-neighbor lookup inside the residual stream (see [Measurement](measurement.md)).

---

## 4. Operational Reading Discipline

1. **Start on Floor 1 (`nats`):** Establish what actually happened to exclusion walls, survivor flatness, and trajectory displacement on the probability simplex (`D_KL`, `Loss = H(P_D) + D_KL`, `Elim_live`, reference-cone differentials).
2. **Trace transmission across Floor 2 (folding lenses):** Inspect input attention simplexes (`Σ_{j=0}^t w_{t,j} = 1`), layerwise readout projections (`P_l`), and first-order step tangents (`δz = J(θ) Δθ`) to identify which stage folded, saturated, or throttled the simplex shift.
3. **Read Floor 3 strictly as substrate mechanics:** Use `‖h_l‖_2`, channel participation ratios, `d_eff / d`, and weight cosines to diagnose throat capacity, nozzle packing, and backward `1 / ‖x‖_2` damping—remembering that large Euclidean weight motion inside a normalization null space produces **`0.0` Floor-1 logit change**, while small coherent fork repricing can flip `> 90%` of Floor-1 rollouts while leaving `d_eff` untouched.
