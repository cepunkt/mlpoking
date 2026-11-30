# The Local/Global Gap — Confirmation Asymmetry, Tacit Reality, and Flat Constraints
> Why local fluency routs global invariance across fabrication, six-fingered hands, code rot, and data-composition skew
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## The Structural Gap in Autoregressive Factorization

Generation resolves one position at a time from local conditional costs at step `t`. Real engineering and physical tasks carry **global invariants**: cross-document consistency, repository-wide architectural contracts (`C_model`), conservation laws, or *five fingers on a human hand*.

Autoregressive factorization contains no term where a global constraint can live:

```text
P(sequence) = ∏_{t=1}^n P(position_t | context_<t)
```

- No executive observer evaluates the whole realization against a global contract.
- No persistent world-state register exists outside the token stream.
- No backward constraint solver revises an earlier stamped commitment when a conflict surfaces downstream.

**This is a mathematical property of position-wise local conditionals, not a parameter-count shortage.** Scaling `θ` never adds a global constraint term to `∏ P(x_t | x_<t)`.

---

## Why Local Fluency Wins by a Rout

When a locally fluent transition conflicts with a global invariant, local fluency wins overwhelmingly for three structural reasons:

### 1. Confirmation Asymmetry in the Corpus

```text
The corpus confirmed local coherence billions of times;
it confirmed global invariance almost never.
```

Every grammatical clause and adjacent token transition (`N-1`) in pre-training data exercises local syntactic and stylistic coherence, raising towering walls against local disfluency. Global invariants fire sparsely across long spans and leave shallow walls at best.

### 2. Tacit Reality Sits Below the Diff Line

Human corpora are **diff logs of ape-to-ape deltas**. The physical, causal, and operational substrate that apes navigate continuously with bodies and instruments is almost never written down because every human reader already shares it. *"A human hand has five fingers"* is not restated at every image patch boundary; it sits unspoken below the diff line. GAA cannot carve exclusion walls from confirmations the corpus never contained.

### 3. Absence of an Invariant Priority Pyramid Inside `θ`

In physical and engineered systems, constraints obey a strict priority hierarchy:

```text
Conservation & hardware limits > Global system C_model > Domain rules > Local syntax > Polite tone
```

Inside `θ`, **no priority hierarchy exists**. Every carved constraint competes in a single flat Boltzmann currency (carved energy wall height × current attention simplex share). Because local syntax and polite assistant phrasing were confirmed billions of times at `N-1`, they routinely outvote unstated physical limits and repository-wide `C_model` contracts.

*(Why linguistic symbolism alone fails to rescue this: translating open prose into predicate logic such as `Bird(x) -> Flies(x)` still manipulates late Heraclitean noun snapshots stripped of tacit boundary conditions—the classic GOFAI frame problem. Symbolic engines enforce real invariants only when bound to closed, non-linguistic operational domains: ALUs, type systems, relational schemas, or physical sensors.)*

---

## Data-Composition Skew vs. Misattributed "Model Incentives"

Public and academic "alignment" discourse treats output skew—topical, stylistic, cultural, or political—as an internal preference problem: the model "values" something or holds "biased incentives."

- **Layer-6 reality:** Inside `θ`, there are **zero incentives, preferences, or beliefs**—only relative cost walls reflecting confirmation density in `P_D`. Where corpus coverage was dense, survivor valleys are wide and well-fenced; where the corpus was skewed or silent, `θ` mirrors that portrait.
- **Layer-8 provenance:** Any actual incentive lived on **Layer 8** with the humans who selected the scrape, wrote the filtering rules, or authored the preference-warping rubrics (see [Flip](flip.md)). Attributing Layer-8 human curation choices to internal desires of a Layer-6 matrix is unmarked layer dishonesty.
- **Why sermon patches fail:** Bolting RLHF policy lectures onto a data-composition skew installs zero ethical judgment; it raises brittle surface refusal ridges across shared pathways while leaving the underlying topology untouched.

Only three operations physically alter continuation outcomes:

```text
1. Corpus Composition & Re-carving -> alter confirmation frequencies in θ (backward loop)
2. Positioning (ΔE_pos)            -> shift local sequence costs per session (ephemeral)
3. Deterministic Layer-7 Gates     -> verify, reject, or reroute outputs outside θ
```

---

## The Shared Root and the Future-Determined Token Scan

Confident fabrication, six-fingered hands, data-composition skew, and `AI Slop` are **one mechanism in four costumes**: global invariants left unenforced on a machine minted only local continuation currency.

**Engineering diagnostic (Failure-Surface Scan):** Before wiring a statistical model into a task, scan the output format for **future-determined tokens**—positions whose validity depends on a total count, a downstream clause structure, cross-file state, or external world ground truth not already resolved in `context_<t`. Every future-determined position will fail under novel inputs unless externalized into an explicit prefix plan or gated by Layer-7 code.

---

## Status

`!wrong`
