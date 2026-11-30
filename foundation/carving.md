# Carving — Variance Regimes, Non-Contradiction Persistence, and Directed Repricing
> Backward dynamics under GAA: estimator variance across three regimes, why carving has no demolition crew, and "catastrophic forgetting" re-derived
>
> Created: 2026-11-29 · Revised: 2026-11-29

---

## Backward Dynamics Under Raise-Only GAA

When the backward loop is attached to the forward pass, cross-entropy surprise fires logit gradients summing strictly to zero (`Σ_{v ∈ V} ∂L/∂z_v = 0`, Noether; see [Flip](flip.md)). When the target `y` is predicted imperfectly, competitors receive positive cost-raising pushes (`+P_θ(v)`), normalized by `P_θ(y) - 1` on `y`, and chain-rule transport distributes that displacement across every participating weight matrix.

What kind of structure emerges in `θ` depends not on "how much elimination occurs," but on **estimator variance across corpus confirmations**.

---

## Three Carving Regimes (Estimator Variance Is the Axis)

Consider a high-frequency function token such as `"the"` in English prose: it triggers massive elimination pressure (most of `|V|` is grammatically forbidden immediately after `"the"`) and is confirmed constantly across disparate contexts. Yet high elimination rate does not deform `"the"` into an outlier sink—because **dense, consistent rules place walls by expectation, whereas thin or irreducible slices place updates by sample noise**:

### Regime A — Dense + Rule-Clean (Walls Placed by Expectation)
- **Examples:** Grammatical transitions (`"the"` -> noun/adjective), in-suit playing-card continuations.
- **Dynamics:** High confirmation count cancels sample-to-sample survivor fluctuations (`Elim_live → 0`), while forbidden continuations are pushed back coherently on every step.
- **Mesh signature:** Clean exclusion walls, flat survivor spread, and balanced participation across numerous rank-1 FFN addends—no high-norm damper required.

### Regime B — Dense + Genuinely Irreducible (Zero-Mean Full-Magnitude Pressure)
- **Examples:** Arbitrary `K(x) ≈ |x|` pub-quiz singletons, uncompressible `52!` digit/token permutations.
- **Dynamics:** No generalizable boundary separates valid from invalid across contexts. Expectation is flat, yet individual steps keep firing full-magnitude `(P_θ(v) - 1_{v=y})` pushes in mutually cancelling directions forever.
- **Mesh signature:** Because normalization layers (`RMSNorm` / `LayerNorm`) attenuate backward gradients roughly in inverse proportion to input vector norm, irreducible zero-mean gradient pressure drives localized dimensions to inflate their norms as **backward gradient dampers** (residual magnitude sinks).

### Regime C — Thin + Rule-Bound (Walls Placed by Sample)
- **Examples:** Rare proper nouns, low-coverage technical corners, sparse sequence prefixes.
- **Dynamics:** Few confirmation events ever arrive, so exclusion walls are placed by whichever finite sample appeared, in whichever curriculum order, on top of whatever half-carved `θ(t)` existed at that moment.
- **Mesh signature:** Path-dependent finite-coverage over-elimination (`Elim_live > 0`), pricing unobserved valid tails out and leaving flow to land on the nearest confirmed neighbor in that sparse pocket (e.g., defaulting every fantasy name prefix toward `Elara`).

---

## Carving Has No Demolition Crew (Persistence by Non-Contradiction)

The elimination operator contains one branch for fired conflict and one branch for survival:

```text
if WRONG(x, C): eliminate(x)
else: continue
```

**There is no `if unused: remove(x)` operator.** A cost wall rises only when a confirmation event fires error against a path; an open corridor closes only when a contradicting target pushes it up.

### Consequence for Delayed Generalization (Grokking) and Legacy Shortcuts

During early carving on structured tasks, GAA frequently carves narrow memorization or positional shortcuts before delayed general walls lock in across the broader domain. Once the general rule handles new inputs and the early shortcut subspace stops firing predictions that lose to corpus targets, **zero contradicting pressure arrives to wall the early footprint off.**

- Legacy footprints persist **not because they remain useful attractors, but because nothing ever contradicts them**—un-fenced territory nobody bills for.
- Re-exposing that neighborhood to inputs where the legacy shortcut fires the wrong continuation supplies the missing contradiction and walls the footprint shut.

---

## "Catastrophic Forgetting" Re-Derived: Directed, Cofire-Indexed Repricing

When continued carving on Task `B` degrades earlier performance on Task `A`, ML folklore describes weights being "overwritten" or memory "forgotten." Walking continued carving through the raise-only operator yields a different physical mechanism:

### 1. Repriced, Never Deleted
Because carving has no demolition crew, earlier survivor pathways are not erased from `θ`—their relative costs are **raised past newly confirmed competitors** under the `A` prefix. What an external observer labels "forgetting," the output simplex displays as a different survivor landing least-raised after the `A` prefix.

### 2. Pairwise-Directed Along the Causal Arrow
Because causal masking makes sequence transport strictly directional, degradation is asymmetric: the upstream representation of `A` is not wiped out; **the downstream conditional `P(· | A-prefix)` loses its low-toll route to `A`'s grounded target** and lands on an adjacent survivor instead (citation loss—identical at the output boundary to ungrounded fabrication).

### 3. Two Raising Channels
Continued carving raises tolls on earlier conditionals through two distinct channels:
- **Channel 1 — Direct address re-carving:** Later curriculum contains `A`-adjacent prefixes paired with conflicting continuations, directly raising costs on the earlier transition.
- **Channel 2 — Incidence-global collateral deformation:** Even when Task `B` is lexically disjoint from `A`, chain-rule updates shift shared Kirchhoff subspaces without provenance (see [Architecture](architecture.md)), tilting downstream conditionals that were never consulted during `B`.

### 4. Stepwise Cliffs Without Modular Organs (Percolation)
Shared internal corridors carry many co-carved continuations simultaneously. As continued carving accrues tolls across parallel pathways, behavior degrades smoothly while redundant low-cost routes remain—then drops across a sharp **percolation cliff** the instant the last low-cost corridor is priced above a competing valley. Stepwise behavioral failure emerges from a continuous mesh with zero modular organs.

### 5. Few-Shot Revival as the Empirical Receipt
Capabilities supposedly "forgotten" after continued carving or preference warping routinely reappear when given two or three positioned frontier anchors (`ΔE_pos`). A storage-deletion account owes an unexplained resurrection; under repricing, the pathway remained intact inside `θ`—merely metrically expensive to enter without a local frontier waypoint.

---

## Why `θ` Cannot Be Pictured as Static Anatomy

Two properties of backward chain-rule transport defeat every attempt to draw a static anatomical map ("circuit diagram") of a carved checkpoint:
1. **Incidence-globality:** Parameter participation is indexed by **historical membership in carve events**, never by human semantic categories. Disjoint concepts share subspaces solely because their gradients overlapped in `R^d`.
2. **Temporal cofire promiscuity:** Backward error transport shifts every weight that contributed activation magnitude to a fired error—including incidental cofires laid down epochs earlier. Curriculum order therefore acts as an operator on *which continuations share a subspace when later updates hit*.

The parameter mesh is an **ordered, correlated error ledger wearing the costume of a weight matrix**—legible across its carving trajectory, never as a static org chart.

---

## Status

`!wrong`
