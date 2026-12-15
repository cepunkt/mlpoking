# Architecture Sizing (`d × L × H`) — Readout Nozzles, Associative Volume, and Hop Stiffness
> First-principle `[P]` engineering derivations: reading task complexity (`K(rule)` vs. `K(table)`) and relational depth (`L_req`) to size width `d`, layer hops `L`, and attention heads `H`—and why oversizing either `d` or `L` degrades simple tasks
>
> Created: 2026-12-15

---

## Parameters Are Not Fungible Fluid

Aggregate scaling laws treat total parameter count `|θ|` as a single homogeneous volume—as if doubling width `d` and doubling layer count `L` merely poured more of the same capacity into a bucket.

Mechanically, `d`, `L`, and `H` govern **three distinct geometric constraints** ([Architecture](../foundation/architecture.md), [Geometry](../foundation/geometry.md), [Attention](../foundation/attention.md)):
- **Width `d` (`d_model`, `d_mlp`):** Sets the dimension of the shared residual subspace, bounding how many survivor cones can be separated simultaneously at the `W_unembed` readout nozzle and how many arbitrary associations can be packed across `FFN` projections.
- **Depth `L` (`n_layers`):** Sets the **fixed sequential hop budget** every token must traverse between input embedding and readout (`Perlman`).
- **Heads `H` (`n_heads`, `d_k = d / H`):** Sets how many **parallel conserved `1.0` input-attention simplexes** bid concurrently at each hop before merging into one provenance-free Kirchhoff residual stream.

Sizing a stage codec—or intentionally under-sizing a reference cone—starts by separating what the task demands along each axis.

---

## 1. Two Complexity Regimes for Width `d`: `K(rule)` Nozzles vs. `K(table)` Volume `[P]`

Data volume (`N` rows) does not determine required width `d`; **constraint compressibility** does (Kolmogorov `K(x)`, Ashby Requisite Variety; see [Decomposed Stack](decomposed_stack.md)):

### 1. Compressible Relational Rules (`K(rule) = O(1)`) — Bottlenecked at the Readout Nozzle
When valid continuations obey a shift-invariant structural law (grammar, schema conformance, bounded step rules, non-replacement constraints), required width `d` is **invariant to dataset size**—ten thousand training walks and ten million walks require the same `d`.

Here the binding lower bound is the **Boltzmann readout nozzle** (`P_θ(v | x_<t) = softmax(W_U Norm_f(h_L))`):
- Separation of `M` distinct context-conditioned valid survivor sets (`V_live(x_<t)`) requires at least the hyperplane-arrangement floor `d_min ≈ ⌈log_2(M + 1)⌉`, plus normalization-shell overhead (`~2` coordinates absorbed by mean-centering and unit-sphere projection) and factorized coordinate room (`d_nozzle`).
- **Two-stage failure below `d_nozzle`:** Constraining `d < d_nozzle` does not produce uniform random noise. Under raise-only `GAA` (`Σ_v ∂ℓ/∂z_v = 0`), high-frequency coarse exclusions carve first while fine long-lag or low-margin exclusions shed cleanly.
- **Rank saturation and `d - d_eff` drift above `rec_d`:** Once `d ≥ rec_d` closes all rule walls (`Wall_Leak → 0`, `Elim_live → 0`), the post-carve SVD effective rank `d_eff` of `h_L` **saturates**. Because raise-only carving creates exclusion walls rather than point attractors, bloating dense `d ≫ d_eff` leaves `d - d_eff` un-fenced orthogonal null-space directions open—absorbing finite-batch accidents and drifting faster under perturbation than a right-sized mesh.

### 2. Incompressible Key-Value Associations (`K(table) = O(N_facts · H_obj)`) — Bottlenecked at `FFN` Volume
When a task requires recalling `N_facts` arbitrary, non-factorizable pairings (`Key_i → Object_i`, where knowing `N_facts - 1` rows predicts zero bits about row `N_facts`), the bottleneck shifts **out of the readout nozzle and into internal `Q·K` key-addressing and `FFN` superposition volume (`∝ L · d · d_mlp`)**:
- The readout head only needs enough coordinates to point at one target token; internal blocks must hold `O(N_facts · H_obj)` nats of mutually non-interfering associative walls, weighted by confirmation multiplicity `k` (`k` repeats in the carving stream).
- **Inverse-`k` shedding (the low-pass filter boundary):** Shrinking `d` (or adapter rank `r`) back down toward the pure grammar floor `d_grammar` starves `K(table)` capacity in strict inverse confirmation-depth order—evicting `k = 1` singletons first, then rare `k = 2..3` tails, while passing `O(1)` domain grammar and high-`k` shared corridors intact.

---

## 2. Depth `L` vs. Required Hops `L_req`: Starvation vs. Travel Stiffness `[P]`

In a standard decoder stack, **there is no early-exit bypass**: every token marches through all `L` blocks before `W_U` readout. Matching `L` to the task's compositional hop depth `L_req` (how many sequential relational lookups must chain within a single forward pass before an intermediate token can be stamped) exposes an asymmetric bracket:

1. **Under-hopped starvation (`L < L_req`):** Chains deeper than `L` hops cannot close inside one pass ([Architecture](../foundation/architecture.md)). Traversal falls back onto coarse `1..L`-hop surface correlations unless intermediate steps are externalized into explicit tokens.
2. **Matched geodesic depth (`L ≈ L_req`):** Every block performs measurable distributional work (`D_KL(P_l ‖ P_{l-1}) > 0`), turning orthogonal corners across the manifold with minimal redundant graining.
3. **Over-hopped travel stiffness (`L ≫ L_req`):** If a task resolves in `1–2` hops yet the stack forces traversal through `6–12+` blocks, the `L - L_req` surplus blocks do not sit as identity wires:
   - Each surplus hop executes another irreversible `1.0`-simplex attention collapse ([Graining](../foundation/graining.md)) and nonlinear `FFN` + normalization fold on an already-resolved state.
   - Under raise-only `GAA`, redundant blocks align into **collinear self-confirming ruts** (`cos(Δh_l, h_{l-1}) > 0`), stiffening the trajectory's inertia so late context shifts (`ΔE_pos`) struggle to steer it and simple-task carving slows down.
   - *(Why sparse `MoE` sidesteps hop stiffness:* Horizontal expert routing `E · d_exp` expands `K(table)` associative storage **without** adding vertical sequential `L` hops, keeping active per-token width `k · d_exp` and hop count `L` compact.)

---

## 3. Head Count `H` and Rotary Phase Room (`d_k = d / H`) `[P]`

At fixed width `d`, splitting attention into `H` heads trades **parallel `1.0`-simplex slack** against **per-head key-resolution rank `d_k`**:
- **Too few heads (`H = 1` on multi-constraint prefixes):** A single `1.0` budget cannot simultaneously dedicate full weight to an `N - 1` syntactic neighbor, a long-range entity key, and a preamble null-sink without fractional mixture dilution. `H` heads provide `H` independent `1.0` budgets per block.
- **Too many heads (`d_k = d / H` starved):** `RoPE` consumes coordinates in `2 × 2` orthogonal rotation planes (`d_k` must be even; see [Position](../foundation/position.md)). Shrinking `d_k` below the key-discrimination rank starves `Q · K^T / √d_k` alignment, causing heads to smear mass broadly across competing prefix keys (`H(w_l)` rises).

As an operational ratio band, keep `d_k` even and at least wide enough to span independent positional + semantic key axes (`d_k ≥ 4..8` on compact toy/cone rigs; `d_k ≈ 64..128` on open-vocabulary language codecs), scaling `H` only when parallel concurrent lookups demand separate `1.0` budgets.

---

## 4. Pre-Flight Estimation and the `3`-Point Bench Bracket `[P]`

Rather than guessing one architecture in the dark, size stage codecs and reference cones with a deterministic **estimate-then-bracket** pass (companion runnable benchmarks live in `mllabs`):

1. **Audit the task before Step 1:**
   - Measure `|V_nom|`, rule entropy floor `H(P_rule)` (or countable slice `|V_live|`), distinct local/global rule cones `M` (`d_nozzle` estimate), arbitrary table rows `N_facts × H_obj` (`K(table)` invoice), and single-pass relational chain depth `L_req`.
2. **Run a `3`-point bracket (`~0.5×`, `1.0×`, `1.5–2.0×`) along `d` and `L` on a short pilot carve:**
   - **Width diagnostic (`d`):**
     - `Wall_Leak > 0` with `d - d_eff → 0` (full rank utilization): **width-starved** (or intentionally positioned as a low-pass reference cone).
     - `Wall_Leak → 0`, `Elim_live → 0`, and `d_eff` plateaus as `d` doubles: **matched width** lies at the knee where `d_eff` first saturates (`rec_d`).
   - **Depth diagnostic (`L`) via per-layer `D_KL(P_l ‖ P_{l-1})`:**
     - `Wall_Leak` persists even as `d` doubles (`d - d_eff` already wide): **hop-starved (`L < L_req`)**—add depth or externalize intermediate tokens.
     - Early blocks finish all `D_KL(P_l ‖ P_{l-1})` movement while the trailing half of the stack sits flat/collinear and resists `ΔE_pos` shifts: **over-hopped (`L > L_req`)**—trim surplus blocks to remove travel stiffness.
