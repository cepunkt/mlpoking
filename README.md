# mlpoking: Systems Mechanics of Autoregressive Models
> What statistical sequence machines actually compute, what they can't do, and where they fail.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24729502.svg)](https://doi.org/10.5281/zenodo.24729502)

<p align="center">
  <img src="assets/spirograph_banner.png" width="90%" title="Constraint Topology (CSC / SCS) and Positioning">
</p>

## Why This Exists

I'm a systems engineer. Statistical sequence machines are moving into production infrastructure, so they became my concern.

I don't buy demo promises. I'm used to stress-testing. When a new component enters a stack, I don't need a tour of where it works on the happy path - I need its failure conditions. What it actually computes, what it categorically can't do, and where the boundaries sit when load or input gets ugly.

Most ML literature gets in the way of that. Anthropomorphic shorthand - *"learning," "attention," "reasoning," "alignment," "forgetting," "hallucination neurons"* - reads smoothly in papers and pitch decks, and tells you nothing useful when a pipeline drifts or silently corrupts state at 3 AM.

Once I stripped the metaphors back to the matrix equations, the mechanics weren't alien at all. They were things I already knew from other engineering domains.

## The Reframe

Standard framing says a model "learns patterns" from data and reaches for the right answer.

That's backwards. Nothing is acquired. All representable freedoms exist at random initialization, and training raises cost walls against corpus violations until what remains looks coherent:

```text
if WRONG(x,C): eliminate(x)
else: continue
```

`RIGHT(x) ≈ ¬WRONG(x, C)`. At backprop, `C = corpus` judges the weights. At inference, `θ` is frozen (`Δθ = 0`) and `C = θ` judges continuations.

That negative operator was already familiar from every `NAND` / `NOR` logic chip in silicon (Peirce, Sheffer): a single universal operator *has* to carry exclusion. Everything else around the forward pass matched older engineering laws too:
- **Continuous mesh, zero local provenance:** Parallel branches sum into one residual stream (`Kirchhoff's Summensatz`) across a fixed `L`-layer hop budget (`Perlman`). Gradients sum without addresses. There is no "grammar head" or "reasoning circuit" inside the weights.
- **Conserved `1.0` budgets:** Both attention allocation (`Σ_{j=0}^t w_{t,j} = 1` across growing context positions) and output readout (`Σ_{v ∈ V} P_v = 1` over vocabulary `|V|`) are locked by shift-invariance (`Noether`). Nothing is "forgotten" in an exact KV cache - early constraints just get outbid as the denominator grows. And because `1.0` of probability mass has to land somewhere (`ansurance`), silence is illegal: `null` doesn't exist inside `θ`.
- **Unregulated plants:** At inference the error loop is detached (`Δθ = 0`), there is no out-of-band actuator into `θ`, and pasting error tracebacks back into the prompt just feeds the disturbance channel (`Wiener`, `Ashby`, `von Neumann`).

## Traversal and the Stack Boundary

At inference, generation samples relative Boltzmann energies across frozen `θ`:

```text
P(token | context) ∝ exp( -[ E_θ + ΔE_pos ] / T )
```

- **`E_θ`** - Base cost walls from foundation carving and post-training warping (fixed gravity; never dilutes).
- **`ΔE_pos`** - Ephemeral cost shift from your current context sequence (positional thrust; leaves zero trace in `θ`).

You can't teach a frozen mesh at runtime, and you can't bargain with it. Like dropping a pen into a Spirograph gear, the teeth (`θ`) are already cut - you only pick which hole (`ΔE_pos`) to start from, and watch each step collapse through attention and sampling graining (`Landauer`).

Described in engineering terms with working math behind them, the whole zoo of "weird AI quirks" - confident fabrication, context rot, sycophancy, RLHF collateral damage, recursive model collapse, coding-agent backlog blow-ups - drops out of one mechanism. And the architectural boundary becomes obvious:

```text
Layer 8 — User / Principal  : Humans ONLY (intent, IAM authority, accountability)
Layer 7 — Application       : Deterministic code, schemas, state registers, gates
Layer 6 — Presentation      : Statistical models (lossy format/sequence codecs)
```

Keep statistical models on **OSI Layer 6**, enforce invariants and `null` abstention behind deterministic **Layer-7** gates, and never hand **Layer-8** credentials or accountability to a float matrix where nobody is home (`PEBNOIH`).

---

## Start Here & Fast Reference

- **[Introduction](INTRODUCTION.md)** - Single-pass walkthrough from the operational failure surface to the OSI Layer-6 boundary (~5 minutes).
- **[Cheat Sheet](CHEATSHEET.md)** - One-page bench card: core equations, failure-mode diagnostic table, the Ten Operational Mantras, and pre-flight checks.
- **[Notation Foundation](foundation/notation.md)** - Complete logical, information-theoretic (`nats` vs. `bits`), and matrix symbol reference.

---

## Repository Map

### 1. Foundation (`foundation/`)
Timeless mechanism, classical bounds, and nat-level accounting.

- **[The Kernel](foundation/kernel.md)** - One negative operator (`336 Shannon`), `C = θ` forward, `C = corpus` backward.
- **[Notation](foundation/notation.md)** - Logical (`¬WRONG`), panel (`nats` / `bits`), and matrix/thermodynamic symbols and exact identities.
- **[Shoulders](foundation/shoulders.md)** - The Giants who proved the walls and ceiling (Heraclitus to Shannon, Wiener, Kirchhoff, Noether, and Perlman) + the Dunce Cap Corner of rejected frames.
- **[Cybernetics](foundation/cybernetics.md)** - Wiener, Ashby's Requisite Variety, Conant-Ashby `C_model`, von Neumann gates, and why models cannot return `null`.
- **[The Flip](foundation/flip.md)** - Negative completeness, initialization closure, raise-only dynamics (`Σ ∂L/∂z_v = 0`), and `C` as a Layer-8 fossil.
- **[Architecture](foundation/architecture.md)** - Pre-carve vs. corpus elimination, fixed `L`-hop budgets, `ansurance` (anti-silence), and the Kirchhoff decomposability wall.
- **[Geometry](foundation/geometry.md)** - Why nothing in the forward pass computes Euclidean distance, the three mathematical floors (Simplex `nats`, Non-Linear Folding, Euclidean Shadows), and honest shadow reading.
- **[Entropy](foundation/entropy.md)** - Shannon wire surprise vs. Boltzmann landscape costs, why `θ` holds nats rather than bits, and Jaynes' two-column split.
- **[Graining](foundation/graining.md)** - The two irreversible per-step compressions against reality (attention mixture collapse + sampling stamp) and why discrete quantization is forced.
- **[Attention](foundation/attention.md)** - Conserved `1.0` Noether simplex vs. linearly growing `t`, exact KV storage, simplex outbidding, and autoregressive self-refeed.
- **[Position](foundation/position.md)** - Sequence order in the corpus, RoPE and causal masks as the coordinate room, carved `N-1` discounting, and preamble starvation.
- **[The Local/Global Gap](foundation/local_global.md)** - Position-wise local conditionals vs. global invariants, tacit reality below the diff line, and flat constraint currency.
- **[Carving](foundation/carving.md)** - Three estimator-variance regimes, persistence by non-contradiction (no demolition crew), and "catastrophic forgetting" as directed repricing.
- **[Warping](foundation/warping.md)** - SFT and RLHF/DPO price lists, Maxwell's sorting invoice, the severed steering column, and why the KL leash fails Ashby twice.
- **[Measurement](foundation/measurement.md)** - Closing both sides of the pipe (`Loss = H(P_D) + D_KL`), the `Elim_live` ledger in nats, and countable slices inside natural corpora.
- **[Glossary](foundation/glossary.md)** - Canonical engineering handles, provenance axes, boundary-verdict nouns, and closed metaphor exploit ports.

### 2. Engineering (`engineering/`)
Operating, sizing, and composing statistical components inside real systems.

- **[Stack Boundary](engineering/stack_boundary.md)** - Crossing water vs. worshipping bridges, `CVE-2017-LLM`, OSI Layer 6 vs. Layer 8 (`PEBNOIH`), and `"vibes"` vs. `"skill issue"`.
- **[Positioning](engineering/positioning.md)** - Context as inference control surface (`ΔE_pos`), causal vs. positional order, Lana (`dB`) budgets, and the examples rule.
- **[The Ten Positioning Mantras](engineering/mantras.md)** - Operational rules for bridging global human intent across a strictly local machine: artifact nouns (`log` vs. `summary`), reverse-diffing out `E_θ` defaults, local slot scaffolds, and invariant vs. accident.
- **[Architecture Sizing (`d × L × H`)](engineering/sizing.md)** - `K(rule)` readout nozzles vs. `K(table)` `FFN` volume, `L < L_req` hop starvation vs. `L ≫ L_req` travel stiffness, `H` parallel `1.0`-simplex slack, and the `3`-point bench bracket.
- **[Decomposed Stack](engineering/decomposed_stack.md)** - `d - 1` dimensional exposure, `52!` singleton and math-in-weights rot, leaky text tool-loops, and Unix Layer-6/Layer-7 pipes with scoped single-job LoRAs.
- **[White-Box Trajectory Telemetry](engineering/trajectory_telemetry.md)** - Climb-gated Two-Wing geodesic ditches (`¬Coast ∧ ¬Panic`) and full-depth `lm_head`-free horizontal `1.0`-simplex binding.
- **[Cramped Reference Cones (Low-Pass Parity)](engineering/reference_cones.md)** - Why generalist LLM judges invert (`r < 0`), structural Kolmogorov low-pass filtering (`60%+` noise rejection + `k = 1` singleton eviction), one-sided `S_out`, `Parallel - Series` chutes, and `Bridge B` cross-tokenizer `nat` conservation.
- **[`0`-Vocabulary Bidirectional Path Reading](engineering/zero_vocab_paths.md)** - Lexical camouflage vs. `0`-vocab `[T × C]` telemetry, lifting `-∞` causal blinders (`A ↔ B`) across bridge wakes, `Short / Medium / Full` scale triangulation, and the Aperture-Supervision Law.
- **[Normalization Topologies & Euclidean Traps](engineering/euclidean_traps.md)** - `Pre-Norm` vs. `Post-Norm` / `Post-Sublayer RMSNorm` sign flips, `1 / H` head-averaging washout, damper clamping (`"H-Neurons"`) manufacturing phantom overconfidence, and duplicate-prompt benchmark leakage.
- **[Von Neumann Restoration Gates & Traversal Policy](engineering/restoration_gates.md)** - Parallel independent organs vs. Stage-2 BERT stacking (`DPI`), Out-of-Fold gate calibration, the five physical traversal states (`Common | Worked | Singleton Chute | Bluff | Drift`), and `clinical_triage` vs. `benchmark_audit` Layer-7 policies.
- **[Engineering Glossary](engineering/glossary.md)** - Operational definitions for stack boundaries, `d × L × H` sizing, trajectory telemetry, low-pass reference cones, `0`-vocab path readers, and restoration gates.

### 3. Observations (`observations/`)
Field phenomena, autopsies, and mechanical paper translations.

- **[Phenomena & Negations](observations/phenomena.md)** - Reversal failure, the seven-class negation taxonomy, the Alex Basin, context drift, six-fingered hands, comma catastrophe, BPE grain limits, and grokking footprints.
- **[Sinks & Localization Fallacies](observations/sinks.md)** - Why "hallucination neurons" mistake flood-plain landing footprints for organs, the common-cause coverage fork, and token vs. residual sinks.
- **[Model Collapse & Agent Loops](observations/collapse.md)** - 1948 photocopy loss, why real-data mixing breaks survivor cancellation, in-context agent loops, and why Skynet dies on wrenches.
- **[Coding Autopsy](observations/coding.md)** - Holding `C_model` vs. twelve Scrabble boards, compiler tracebacks breeding `|| true` theater, accretion coral, and Little's Law (`L = λW`) on agent-driven backlogs.
- **[Attention Is All You Need: Mechanical Translation](observations/attention_paper/README.md)** - Vaswani et al. (2017) translated from anthropomorphic shorthand into linear algebra and thermodynamics, plus [Sheet 4](observations/attention_paper/sheet4.md) (`RoPE`, `KV` cache, `RMSNorm`, `SwiGLU`).
- **[CVE-2017-LLM](observations/CVE-2017-LLM.md)** - The unpatchable `NO_AUTH` linguistic port in *Homo sapiens* (`WONTFIX`).
- **[Prophecies](observations/prophecies.md)** - Nostra-tech-damus verse for the metal minds era.

*(Frozen snapshot of the original `2025-12` release lives in [`archive/2025-12/`](archive/2025-12/).)*

---

## Working Model, Not Gospel

The [Kernel](foundation/kernel.md) carries status `!wrong` ("not eliminated yet") - in Popper's sense, that's the highest rank a working engineering model can claim.

Two entrance questions, nothing else required: *Are you interested?* and *Will you poke at it?*

Found a broken prediction, a tighter measurement, or a cleaner counterexample? Open an issue. I don't mind being wrong - I mind being wrong when I could know better.

## Related Repositories

- **[cepunkt/mllabs](https://github.com/cepunkt/mllabs)** - Deterministic, single-machine bench experiments and SVG telemetry receipts for each foundation and engineering derivation (CC0-1.0).
- **[cepunkt/mlworkshop](https://github.com/cepunkt/mlworkshop)** - Open horizon investigations, pre-registered `[P]` mechanism hypotheses, and kill conditions (CC0-1.0).
- **[cepunkt/natspace](https://github.com/cepunkt/natspace)** - Modular `nat`-space signal telemetry (`NatScope`, `NatPrism`, `NatPath`, `NatGate`) for open-weight and closed-API stacks (Apache-2.0).
- **[cepunkt/mltripwire](https://github.com/cepunkt/mltripwire)** - Single-pass geodesic hallucination tripwire, privacy-evicting Ashby `LoRA` twins, and `0`-vocabulary strip-chart readers (Apache-2.0).
- **[cepunkt/mlcosplay](https://github.com/cepunkt/mlcosplay)** - Structured collaboration frames and domain positioning.

## License & Reference

CC0 1.0 Universal - Public domain. Take it, test it, break it, build on it. No attribution is required; if a reference handle is useful for notes or papers:

```bibtex
@misc{cerny2026mlpoking,
  author       = {Cerny, Andreas},
  title        = {{mlpoking}: Systems Mechanics of Autoregressive Models},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24729502},
  howpublished = {\url{https://github.com/cepunkt/mlpoking}},
  note         = {GitHub: cepunkt. CC0-1.0}
}
```

---

Mirrors: [`git.siglost.at/cepunkt/mlpoking`](https://git.siglost.at/cepunkt/mlpoking) · [`cgit.siglost.at/mlpoking.git`](https://cgit.siglost.at/mlpoking.git) · Contact: [`cepunkt@siglost.at`](mailto:cepunkt@siglost.at)

*Ex hominibus, per machinam.*
