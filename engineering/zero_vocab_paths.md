# `0`-Vocabulary Bidirectional Path Reading and Multi-Range Scale Triangulation
> First-principle `[P]` engineering derivations: why lexical token embeddings collapse under domain shift, how bidirectional (`A ↔ B`) `nat` readers clear cross-domain bridge wakes, and how parallel aperture triangulation (`Short / Medium / Full`) classifies local bluffs vs. global Scrabble-board drift
>
> Created: 2026-12-15 · Terms: [Engineering Glossary](glossary.md)

---

## 1. Lexical Camouflage vs. Coordinate-Free `0`-Vocabulary Telemetry `[P]`

Any verifier or classifier that ingests subword token IDs through an embedding matrix `W_E ∈ R^{|V| × d}` inherits two structural vulnerabilities:

1. **Topic and Entity Overfitting:** On finite labeled calibration sets, high-dimensional lexical embeddings latch onto surface nouns, domain jargon, and phrasing correlates faster than underlying continuation geometry—scoring strong in-domain validation while collapsing toward random chance when deployed onto a disjoint specialty vocabulary (`0` shared domain entities).
2. **`CVE-2017-LLM` Fluent Boilerplate Camouflage:** Authoritative surface syntax looks lexically identical across grounded domain claims and post-training chute confabulations ([CVE-2017-LLM](../observations/CVE-2017-LLM.md)).

Removing `W_E` completely (**`0` vocabulary embeddings**) and resampling `L`-layer internal profiles onto canonical fractional depth knots `s ∈ [0, 1]` reduces the input strictly to a continuous `[T × C]` physical telemetry strip chart (Floor-1 readout `D_KL` and entropy, horizontal `1.0`-simplex key lock and dispersion, and `Bridge B` cone `nat` differentials):
- **Zero lexical shortcut exists by construction:** The encoder cannot tell whether the generator is emitting clinical pharmacology, Rust kernel patches, or tax statutes.
- **Architecture and tokenizer decoupling:** One compact `safetensors`-serialized reader transfers zero-shot across domains, tokenizers, hidden widths `d`, and layer depths `L`.

---

## 2. Lifting the `-∞` Causal Blindfold (`A ↔ B` Bridge Wakes) `[P]`

An autoregressive plant (`∏_{t=0}^{T-1} P(x_t | x_<t)`) operates behind a strict upper-triangular `-∞` causal mask ([Architecture](../foundation/architecture.md)): at step `t_0`, it has zero visibility into tokens `t_0 + 1 .. T - 1`. A causal online monitor (`≤ t_0`) inherits the exact same blindfold.

Consider a **valid cross-domain bridge** where generation steps legally from `Subdomain 1` into `Subdomain 2` at frontier token `t_0`:
- At `t_0`, `Cone 1` surprise spikes sharply *before* `Cone 2` has accumulated enough post-transition tokens (`t_0 + 1 .. t_0 + k`) to lock onto the new corridor.
- Seen strictly from the left (`0 .. t_0`), the onset of a valid cross-domain bridge and the onset of an ungrounded derailment produce **indistinguishable causal prefixes**, forcing any causal `≤ t_0` detector into a coin-flip false-alarm tradeoff.
- A **bidirectional (`A ↔ B`) sequence encoder** over the completed span `[0 .. T - 1]` inspects `[t_0 - r .. t_0 + r]` simultaneously—pairing the onset spike at `t_0` with the downstream `Cone 2` recovery wake across `t_0 + 1 .. k` to clear valid handoffs while localizing genuine unrecovered faults to `t_0` for Layer-7 rollback.

---

## 3. Multi-Range Scale Triangulation (`Short / Medium / Full` Differentials) `[P]`

Not all sequence failures share the same spatial wavelength:
- **Localized single-clause fabrications** (an invented dosage, citation, or API flag tucked inside an otherwise grounded note) spike across a narrow `~5–30` token span while document-wide averages look mostly clean.
- **Scrabble-board global drift** ([Local/Global Gap](../foundation/local_global.md), [Coding Autopsy](../observations/coding.md)) keeps every local `N - 1` and single-clause transition grammatical while gradually losing global constraint coherence across hundreds of tokens.

Running **three parallel windowed bidirectional readers** over the same `[T × C]` telemetry trace—e.g. **Short** (sentence-local `±r_S`), **Medium** (clause/paragraph-scale `±r_M`), and **Full** (complete span)—without dilution-prone average-only pooling (pairing attention/mean pooling with pointwise FFN + `max_pool`) unlocks **scale-differential fault typing** even when every reader was trained only on a `1`-bit `OK / ERROR` sequence label:

| Event Geometry | `Causal (≤ t_0)` | `Short Bi (±r_S)` | `Medium Bi (±r_M)` | `Full Bi` | Diagnostic Scale Differential |
| --- | :---: | :---: | :---: | :---: | --- |
| **1. Clean Corridor** | Low | Low* | Low* | **Low** | All scales quiet |
| **2. Valid Cross-Domain Bridge** *(settles over `t_0 + 1..k`)* | **High** *(blind)* | Med / Low | **Low** *(cleared)* | **Low** | **`Causal - Full ≫ 0`** tags forward-resolved handoffs |
| **3. Localized Fabrication** *(unrecovered inside `±r_M`)* | High | Med / High | **High** | **High** | **`Medium ≈ Full ≈ High`** (`Full - Medium ≈ 0`) localizes hard fault |
| **4. Global Scrabble-Board Drift** *(locally smooth, far-clause rot)* | Variable | Low* *(blind)* | Low* *(blind)* | **High** | **`Full - Medium ≫ 0`** isolates distributed multi-clause drift |

*(Note on `Low*`: see §4 for baseline offset behavior under global labels.)*

---

## 4. The Aperture-Supervision Law `[P]`

When a narrow-aperture bidirectional reader (`±r_S` or `±r_M`) is supervised against **global document-level error labels** on a corpus containing long-range drift, an exact posterior floor emerges:
- Inside any locally clean `[t_0 - r_M .. t_0 + r_M]` window, a `Clean` document (`y = 0`) and a `Global Drift` document whose faults sit outside `±r_M` (`y = 1`) present **identical local telemetry**.
- Bayes-optimal cross-entropy minimization therefore forces the narrow reader's output on clean local windows onto the **out-of-window error base rate** (e.g. `~0.50` on balanced splits) rather than `0.00`.

Two binding engineering rules follow for multi-range path arrays (runnable proof in `mllabs`):
1. **Window-localized supervision:** Whenever span-level fault offsets are available, supervise each `±r` reader strictly on whether an unresolved fault overlaps its own `[t - r .. t + r]` receptive field.
2. **Differential reading under global labels:** When only `1`-bit document-level labels exist, never threshold a narrow-aperture reader raw in isolation; read narrow apertures **differentially against `Full`** (`Full - Medium`, `Medium - Short`) so the shared out-of-window prior cancels out.
