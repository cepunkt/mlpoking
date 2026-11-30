# Entropy — The Three Surfaces, the Nats Medium, and the Two-Column Circuit
> Shannon wire surprise, Boltzmann internal energy walls, why `θ` stores nats rather than bits, and Jaynes' two-column discipline
>
> Created: 2026-05-26 · Revised: 2026-11-29

---

## The Interaction Pattern

The operating system is a **Shannon surprise channel traversing Boltzmann cost landscapes**. Two engines—ape and contraption—exchange signal across a boundary: the ape injects a Shannon surprise gradient, and the contraption dissipates it through carved Boltzmann energy walls into a least-raised surviving continuation.

### Apparatus Units vs. Signal Units

Information is defined by Shannon (1948) in **bits** (`log_2`) or **nats** (`ln`). **Tokens are apparatus plumbing, not signal units:**

```text
Measuring information in tokens is
measuring temperature in how big the thermostat is.
```

The BPE token grid is a hardware memory-bandwidth and vocabulary-compression convenience downstream of corpus typography and merge tables. Never mistake apparatus units (token counts, chars-per-token, perplexity-per-token) for signal units (nats of surprise and exclusion).

---

## Store-Medium Ruling: `θ` Holds Nats of Exclusion Pressure, Not Bits

A persistent category error treats model weights as a bit-addressed database ("how many bytes of facts fit per parameter").

**Weights store continuous cost surfaces—nats of exclusion pressure—never bit-addressed records:**
- **Bits ask *"how much is written"* (panel ledger):** Kolmogorov complexity `K(x)` and Rissanen's Minimum Description Length (`MDL`) are valid **outside observer bookkeeping** quantifying how much state space had to be excluded to isolate a continuation.
- **Nats ask *"how expensive is it to be wrong"* (mesh medium):** Inside `θ`, GAA tilted relative energies (`E_i = -logit_i`) so corpus-violating paths carry high nat tolls. Bit-denominated ratios (`bytes/param`, `chars/token`) only measure the shadow cast onto token typography—reading the paint rather than the pressure.

Nat-native probes measure local energy displacement under context perturbation, logit-mass shifts, and Fisher-information curvature (the local field-bending cost in nats).

---

## The Three Entropy Surfaces

Most confusion in ML entropy discussions comes from switching silently across three distinct surfaces:

### 1. Shannon — The Wire and Panel Currency (External)

Shannon entropy lives on the **exchange and measurement boundary**:
- **Input (wire in):** The operator's sequence injects surprise (`nats`) into the active prefix state.
- **Output (wire out):** The stamped symbol after sampling graining, detokenized back onto the wire.
- **Carving pressure (backward):** Cross-entropy loss (`Loss = H(P_D) + D_KL(P_D ‖ P_θ)`) measures how strongly the corpus continuation surprises current pricing. Error is surprise; GAA raises costs on offending competitors via the chain rule.

### 2. Boltzmann / Gibbs — The Landscape Currency (Internal)

Inside the forward pass, nothing counts bits. The matrix stack resolves via **Lagrange/Hertz force-free geodesic flow** across relative Boltzmann energies:

```text
P(token | context) ∝ exp(-[E_θ + ΔE_pos] / T)
```

- `E_θ`: base cost topology from frozen weights (carved gravity).
- `ΔE_pos`: ephemeral cost shift from positioned context (inference thrust).
- `T`: temperature (pre-graining spread gear ratio; `1/T = ∂S/∂E`).

Internally there are only **relative energy walls and survivor basins**. Least-raised survivors retain exponentially larger share of the partition sum.

### 3. The Output Simplex — The Currency Exchange Counter

The final readout projection and softmax convert internal Boltzmann energies into a normalized probability offer over `|V|` (`Σ_{v ∈ V} P_v = 1`). This boundary is where internal landscape costs meet external panel probabilities—and where careless analysis conflates internal topology with single-step output spread.

---

## The Full Circuit

```text
         SHANNON (wire / panel)            BOLTZMANN (internal mesh)
ape signal ──tokenize──> sequence state ──traverse──> energies (E_θ + ΔE_pos)
                               │                             │
                               │      geodesic flow          │
                               │      through carved θ       │
                               ▼                             ▼
                     attention graining               logits surface
                               │                             │
                               └───> sampling graining <─────┘
                                             │
                                       one stamped symbol
                                             │
                                       ──detokenize──>
                                       Shannon out (wire)
```

Shannon outside, Boltzmann inside, irreversible graining (see [Graining](graining.md)) at the borders. Attaching the backward loop runs the exchange in reverse: Shannon cross-entropy surprise -> chain rule -> reprices Boltzmann cost walls in nats.

---

## The Two-Column Discipline (Jaynes & Prigogine)

Keep the **World Column** (physical state flow and dissipation) strictly separated from the **Panel Column** (observer bookkeeping):
- **Forward (World Column — Boltzmann & Prigogine):** Physical state evolution, energy dissipation, and dissipative continuation structure (`SCS`). Closed off from external surprise, an autoregressive loop dissipates gradient to equilibrium slop.
- **Backward / Measurement (Panel Column — Shannon & Jaynes):** As Jaynes (1957) proved, informational entropy on the instrument panel is the observer's honest accounting of pre-resolution uncertainty under stated constraints—never a physical fluid sloshing inside the matrices.
- **The Bridge (`P ∝ exp(-E/T)`):** A currency conversion at the readout boundary, never an identity merging the two columns.

---

## Typed Entropy Handles

**Rule: Name the surface and distribution before writing an equation.**

| Handle | Distribution / Surface |
|--------|------------------------|
| **Raw / Vocabulary Entropy (`ln\|V_nom\|`)** | Maximum continuation freedom of the nominal token alphabet prior to constraints |
| **Dataset Entropy (`H(P_D)`)** | Irreducible continuation freedom and structure in the confirmation corpus |
| **Constraint Baseline (`H(P_rule)` / `ln\|V_live\|`)** | Remaining survivor freedom after ideal task rules exclude forbidden continuations |
| **Model Predictive Entropy (`H(P_θ)`)** | Spread over next-step continuations on the output simplex under fixed `θ` and prefix |
| **Entropy Rate** | Asymptotic per-step uncertainty across sequence length |

Low `H(P_θ)` is still wrong whenever probability mass concentrates on constraint-violating or exhaustion-sink tokens. Single-step `H(P_θ)` is one slice of the exchange counter; closing the ledger requires comparing against `ln|V_live|` (`Elim_live`; see [Measurement](measurement.md)).

---

## Status

`!wrong`
