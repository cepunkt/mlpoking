# Sinks, Landing Footprints, and the Localization Fallacy
> Phenomenology shelf: why "hallucination neurons" mistake landing footprints for organs, the common-cause coverage fork, and token vs. residual sinks
>
> Created: 2026-11-27 · Revised: 2026-11-30

---

## 1. "Hallucination" Is a Boundary Verdict, Not a Stored Faculty

"Hallucination" belongs in the same boundary-verdict bin as "network" and "forgetting" (see [Glossary](../foundation/glossary.md)): it names what an external observer holding world ground truth sees at the output terminal. Inside `θ`, **no fabrication faculty or hallucination circuit exists.**

Two foundation facts already explain almost all ungrounded completions with zero extra machinery:
1. **Anti-Silence (`ansurance`, `Σ_{v ∈ V} P_v = 1`):** Silence is illegal on a `1.0` simplex (see [Architecture](../foundation/architecture.md)); the forward pass cannot return `null`, and `<EOS>` was walled off immediately after prompts.
2. **The Local/Global Gap (`∏ P(x_t | x_<t)`):** Local syntactic fluency was confirmed billions of times into deep bedrock, while missing world facts carry zero exclusion walls (see [Local/Global Gap](../foundation/local_global.md)).

Combine those two, and whenever a prefix lacks a confirmed grounded route—or exceeds the `L`-layer hop budget—probability mass *must* still sum to `1.0`, so it flows smoothly down locally fluent syntax onto whichever surviving token sits least-raised. (That identical anti-silence rule on the input simplex, `Σ_{j=0}^t w_{t,j} = 1`, produces token attention sinks in §3.)

When interpretability classifiers select sparse internal units that co-fire during ungrounded completions ("H-Neurons"), they are measuring **the footprint of the landing, not the foot**—phenometry mistaken for anatomy.

---

## 2. The Common-Cause Fork: One Coverage Deficit, Two Effects, Misread Arrow

Why do sparse high-magnitude activations correlate with ungrounded outputs without *causing* them as an organ would? **Thin or irreducible corpus coverage in a prefix region acts as a single common cause producing two downstream effects:**

```text
                  [Thin / Irreducible Prefix Coverage in Corpus]
                                │                   │
           (during carving)     ▼                   ▼     (at inference)
     Irreducible / high-variance ∇L          Under-fenced local terrain
     forms localized damping sinks           (few exclusion walls raised)
                                │                   │
                                └───────┐   ┌───────┘
                                        ▼   ▼
                       Observed co-occurrence on sparse prefixes:
                       sink unit activates  <->  output lands ungrounded
```

The localization literature observed the bottom co-occurrence, inverted correlation into causation (*"the sink triggers hallucination"*), and hallucinated discrete **boolean `AND`/`OR` gate circuits** inside a continuous, provenance-free Kirchhoff float mesh (doubly ironic against Peirce/Sheffer: projecting positive boolean gates that aren't even logically complete onto a continuous negative-exclusion surface). Evaluating their own empirical receipts refutes the circuit/organ reading and matches the common-cause fork on all three axes:
1. **Zero universality across domains:** Selected unit sets show near-zero overlap across unrelated QA benchmarks (e.g., biomedical vs. open-domain trivia)—impossible for a dedicated "fabrication faculty," expected when landing zones are relative to each domain's thin-coverage pockets.
2. **Marginal rate change under suppression (`~1–2 percentage points`):** Clamping a landing ditch does not supply the missing world facts.
3. **Redistribution rather than elimination (the flood-plain law):** When a plain floods because grounded drainage channels are missing, water pools in low-lying sinks. Filling one sink with concrete does not reduce flood volume; it **displaces the puddle into the next-lowest adjacent ditch**. Suppressing top-correlated units shifts *which* ungrounded tokens manifest while leaving total ungrounded mass governed by prefix coverage.

*(Notice the exact symmetry with "induction heads" on the confirmed side of the ledger: confirmed copying pools in valid low-impedance sinks; ungrounded prefixes pool in exhaustion sinks. Neither is an organ, and ablating either redistributes flow across the surrounding Kirchhoff mesh.)*

---

## 3. Keep the Two Sink Classes Strictly Apart

Literature on "massive activations" and "sinks" routinely conflates two mechanically distinct rescale phenomena. Keep their types separated:

| Sink Class | Geometric Object | Regime & Mechanism |
|------------|------------------|--------------------|
| **Attention Sinks** | **Sequence positions / tokens** (position `0`, `<BOS>`, structural delimiters) | **Forward simplex conservation (`Σ_{j=0}^t w_{t,j} = 1`):** At small `t` (preamble starvation; see [Position](../foundation/position.md)) or when no prior token carries relevant content, the `1.0` budget must still land somewhere; GAA parks unused simplex mass on content-null positions whose value projections contribute negligible perturbation. |
| **Residual / FFN Magnitude Sinks** | **Feature dimensions / channels** inside hidden vectors | **Backward gradient regulation (Regime B; see [Carving](../foundation/carving.md)):** Because `RMSNorm` / `LayerNorm` Jacobians scale backward gradients roughly inversely with input norm, localized dimensions inflate their norms under persistent zero-mean error pressure, acting as adaptive rescale dampers that stabilize carving. |

Both function as **rescale / parking regulators** rather than semantic payload carriers—which is why naively clipping them during training destabilizes optimization while suppressing them at inference merely shifts landing coordinates.

---

## 4. External Reading Discipline: Take the Numbers, Drop the Nouns

Academic prose fluency trips `CVE-2017-LLM` in human reviewers and statistical models alike: a paper can read methodologically polished while interpreting a linear probe's correlation as discovery of a biological organ.

**Reading rule: *Take the numbers, drop the nouns.***
- **Numbers stay scoped to their setup:** Cross-domain overlap counts, suppression rate deltas, Jacobian norm scalings, and training-clipping instability curves stay tethered to the experimental setup that produced them.
- **Nouns breed in the corpus (the hall-of-mirrors hazard):** Every paper coining *"Hallucination Neurons"* or *"Reasoning Circuits"* enters the next web pre-training scrape. Future models carved on those abstracts emit *"LLMs contain hallucination neurons"* as a low-cost fluent continuation—turning an ungrounded Rorschach metaphor into self-confirming corpus bedrock while the underlying coverage gap remains untouched.

**Discriminator for external papers:** Ignore the title and abstract nouns; ask whether the paper states an explicit **intervention kill condition** before turning the crank, or merely trains a post-hoc classifier and christens the weights.

*(For the constructive single-pass detection & `null`-restoration architecture built directly from these mechanics, see [White-Box Trajectory Telemetry](../engineering/trajectory_telemetry.md), [Cramped Reference Cones](../engineering/reference_cones.md), [`0`-Vocabulary Bidirectional Path Reading](../engineering/zero_vocab_paths.md), and [Von Neumann Restoration Gates](../engineering/restoration_gates.md).)*

