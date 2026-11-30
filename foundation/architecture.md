# Architecture — Init-Closure, Hop Budgets, Resolution vs. Throughput, and the Kirchhoff Mesh
> Structural vs. corpus elimination, autoregressive factorization, `ansurance`, and why provenance dies in a continuous mesh
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## Fact One: The Function Is Complete at Initialization

At architectural definition and random initialization, the matrix machinery is complete:

```text
vocabulary      -> the discrete continuation alphabet |V|
dimensions      -> the vector state space d
heads, layers   -> the Q·K relevance and aggregation machinery across L hops
FFN / norms     -> the per-position nonlinear folding, scaling, and projection
```

Everything required to map any sequential prefix onto a normalized vocabulary simplex exists before the first GAA update. Uncarved random weights resolve any input prefix into a valid probability offer; "garbled" is a boundary verdict against `CSC`. The uncarved architecture has a **pricing gap**, never a capability gap.

---

## Two Eliminations, Not One

Elimination occurs across two distinct regimes:

```text
1. Architectural elimination (structural, pre-carve):
   The choice of matrix topology removes operations and continuations
   that cannot be represented in the forward pass. Not "expensive" — absent.

2. Corpus elimination (GAA carving, backward-attached):
   Transported error pressure raises costs on representable continuations
   that violate corpus constraints.
```

Architecture defines *which freedom set exists at all*. Foundation carving reprices relative costs inside that fixed freedom set.

---

## Fact Two: Autoregressive Reduction and Fixed Hop Budgets

For vocabulary size `|V|`, the joint sequence space over length `n` grows as a `|V|^n` tree. Autoregressive factorization reduces that joint space to a one-dimensional walk of local conditionals:

```text
P(sequence) = ∏_{t=1}^n P(position_t | context_<t)
```

Autoregression converts *"represent the exponential joint distribution"* into *"walk one sequential path at linear step cost"*—Monte Carlo commitment per token:
- **One-dimensional causal direction:** Every realized symbol re-enters the next prefix. `A -> B` and `B -> A` are distinct directional continuations; forward carving grants zero reverse lookup.
- **Sequential commitment:** At each step, the distribution collapses to one stamped symbol; unchosen branches vanish without external state rollback.
- **No global constraint term:** The product of local conditionals contains no global invariance check (see [Local/Global Gap](local_global.md)).
- **Beam width is an external pruning wrapper:** Width `1` is single-path traversal; width `k` is beam search; width `|V|^n` is the intractable tree.

### Fixed Depth (`L`) as Compositional Hop Budget

Just as network protocols bound traversal via hop counts (Perlman), sequence architectures enforce **fixed computational hop budgets**:
- **Autoregressive transformers (`L` layers):** Every token receives an identical `L`-hop compositional budget before projection onto `|V|`. Relations requiring more sequential composition than `L` layers resolve in one forward pass must either be externalized into intermediate sequence tokens or fail onto coarser survivor valleys. During backward carving, error transport runs across that same `L`-hop budget.
- **Diffusion models (`S` denoising steps):** Step count acts as a pre-paid iterative elimination schedule—many steps afford gradual trajectory correction, whereas step-distilled / consistency models compress total elimination into a decisive few-hop jump.

---

## Ansurance (Anti-Silence: Silence Is Illegal on a `1.0` Simplex)

**Anti-Silence:** *Silence is illegal on a `1.0` simplex.* Because human corpus records (`CSC`) always had a next token prior to document end, and because output softmax normalization (`Σ_{v ∈ V} P_v = 1`, Noether) maps every `L`-hop forward pass onto the standard simplex with no `null` state, the carved mesh exhibits **ansurance**:
- **Guaranteed answer-class, zero `null`:** Every input prefix resolves to `1.0` of probability mass across `|V|` and stamps a token—flow lands in whichever surviving basin sits least-raised. (The identical anti-silence law on the input simplex, `Σ_{i=1}^t w_i = 1`, forces unused relevance mass onto position-`0` attention sinks.)
- **Why `<EOS>` is not internal silence:** Inside `θ`, `<EOS>` is just another competing vocabulary ID on the `1.0` simplex; if refed without an outer check, `θ` continues emitting tokens past `<EOS>` indefinitely. Generation stops only because an **external Layer-7 loop condition** (`if token == EOS_ID: break`) intercepts that token—and corpus/SFT carving walled `<EOS>` off immediately after prompts until an answer-shaped turn has already been emitted.
- **Opposite degeneracy from deterministic routing:** In Perlman's Spanning Tree Protocol (`RIGHT ≈ ¬loop`), constraints are strong and totally ordered, collapsing the survivor set onto the unique loop-free solution. In natural language, corpus constraints leave astronomically degenerate survivor sets; hardware routing *solves*, whereas language meshes *continue*.
- **Why fabrication has no dedicated organ:** When a grounded path to external world truth is absent from `θ` or exceeds the `L`-hop budget, anti-silence still forces a return value—landing on the least-raised surviving neighborhood.

---

## Resolution vs. Throughput (Why "Network" Is a Boundary Noun)

Calling the artifact a "neural network" conflates two distinct views:
- **Resolution view (system boundary):** Prefix goes in, stamped survivor comes out. Graph vocabulary—*nodes, edges, circuits, relayed signals*—is an external observer's coordinate dressing for interrogating input-output resolution at the boundary.
- **Throughput view (internal operation):** Nothing is mailed along wires between specialist agents. Positioned context folds the logit field against the manifold (`Topology = Manifold + Field = θ`), and state evolution follows geodesic paths left open by carved cost walls (Hertz).

Graph vocabulary describes boundary resolution, never internal operation.

---

## The Decomposability Wall (Kirchhoff's *Summensatz*)

Internally, `θ` is carved as **one continuous parameter mesh**. It is not a committee of specialists, not a bank of feature-detectors, and not an org chart of modules ("the grammar head," "the induction head," "the hallucination neuron").

In classical circuit analysis, Kirchhoff's laws permit modular decomposition because conservation is locally metered at isolated junctions. In a backprop-carved mesh, **Kirchhoff's *Summensatz*** operates across every parallel residual sum (`residual + Σ_h head_h + FFN`), while backward chain-rule transport erases provenance:

```text
Every parameter shifted because of every fired error,
weighted by its participation across the entire mesh.
Gradients sum, and sums carry zero provenance.
No local ledger, no internal cut point, no isolated address.
```

### Graded Ablation Proves the Mesh, Not the Organ

When interpretability studies ablate individual heads or dimensions assigned specific "roles," degradation is smooth and **graded** rather than step-shaped:
- **Step-shaped collapse** would demonstrate isolated modular organs.
- **Graded redistribution** demonstrates a spread function across a redundant mesh.
- Early-adopting heads are **low-impedance sinks** where confirmed flow pooled first during carving. Damming one sink redistributes throughput across parallel co-carved pathways with minor toll increases.

Treating internal ablation as causal attribution fails three ways:
1. Ablation measures the *mesh-minus-the-slice*, never an isolated organ's share.
2. Counterfactual attribution is not a state variable inside `θ`.
3. Perturbing a coupled mesh deforms downstream `LayerNorm`/`RMSNorm` scaling and softmax denominators simultaneously.

### Consequences for Control and Interpretability

- **Capabilities hold no local parameter address:** Editing any internal subspace modulates every behavior co-carved across that subspace.
- **Sparse Autoencoders (SAEs) are external coordinate projections:** Fitting a sparse dictionary post-hoc onto residual activations imposes an observer frame foreign to the forward pass—Rorschach projection in matrix dress.
- **Only distributional confirmation or external Layer-7 gates meet Requisite Variety (Ashby):** Because capabilities are distributed across the whole mesh, reliable control requires stage decomposition across explicit Unix-style Layer-7 boundaries rather than surgery inside a monolith.

---

## Status

`!wrong`
