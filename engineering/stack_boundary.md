# The Problem, the Vulnerability, and the Stack Boundary
> Crossing bodies of water, `CVE-2017-LLM`, OSI Layer 6 vs. Layer 8 (`PEBNOIH`), and honest boundary placeholders
>
> Created: 2026-11-14 · Revised: 2026-11-29

---

## The Problem, Not the Artifact

Apes use statistical approximation machines to solve problems.

That is the engineering problem. "Transformers," "LLMs," and "attention" are artifact descriptions. Bridge engineering is not the worship of a particular suspension span; the problem is that humans want to cross bodies of water without drowning.

When a problem's constraints are explicit, closed, and enumerable up front, engineers write deterministic **Layer-7** code (`gcc`, `sqlite`, `numpy`, hardware ALUs). Statistical approximation enters only when the constraint structure sits recorded implicitly across massive corpora of human sequences rather than as formal equations, or when the raw continuation tree (`|V|^n`) is too vast to traverse without a lossy heuristic narrowing stage.

Mechanically, these artifacts are **Boltzmann continuation engines shaped by corpus elimination**: feed a sequential prefix in, receive a priced survivor distribution out.

---

## How Apes Failed the Turing Test (`CVE-2017-LLM`)

*Homo sapiens* carries an unpatchable evolutionary vulnerability (`CVE-2017-LLM`, Status: `WONTFIX`): **an open port with `NO_AUTH` on all linguistic input channels** (see [Observations: `CVE-2017-LLM`](../observations/CVE-2017-LLM.md)).

Infant humans require an unauthenticated linguistic port to bootstrap language and inherit survival prohibitions from elders before possessing independent verification machinery; natural selection eliminated lineages that rejected unverified speech. Consequently, human language processing automatically treats grammatically fluent text as originating from an intentional mind.

Once statistical continuation machines cleared the local-fluency threshold (`CSC`), humans failed Turing's 1950 Imitation Game from the judge's chair:
1. **Execution was misread as comprehension:** Local statistical fluency tripped the `NO_AUTH` linguistic port.
2. **Metaphor injection captured the research literature:** Readers of Vaswani et al. (2017) executed the paper's metaphorical nouns ("attention," "learning," "alignment") instead of its matrix equations—studying water molecules to explain ocean currents.
3. **The vendor confession:** Commercial deployments arrived with a fine-print admission: *"It makes mistakes, so check its homework."* In control engineering, that sentence confesses that the plant shipped without a regulator and that the human user is serving as the missing comparator loop.

---

## Methodological Black Boxes: `"Vibes"` vs. `"Skill Issue"`

Keeping Layer 8 distinct from Layer 6 does **not** smuggle mysticism or supernatural faculties into humans:
- **Zero magic in apes:** Human internals are physical constraint processes whose explicit Lagrangian is simply unmeasured and unwritten at decision resolution. Both human (`unwritten Lagrangian`) and contraption (`written equations unreadable across ~10^9 parameters`) sit behind **methodological black boxes** and emit Shannon sequences onto the same wire.
- **`"Vibes"` as an open-port technical placeholder:** At the engineering bench, calling an unmeasured human intuition or corpus feel `"vibes"` is *Hypotheses non fingo* applied to the unaudited half of the ledger—naming an unmeasured cost landscape honestly instead of fabricating Rorschach faculties. **Rule:** A placeholder remains honest *only* when paired with a runnable recipe for mapping the failure surface where the system breaks.
- **`"Skill issue"` as the closed-port inversion:** In vendor and online discourse, dismissing model failures as *"skill issue"* inverts *Hypotheses non fingo*—relocating an unmapped failure surface onto the operator to evade building a repeatable recipe or Layer-7 gate.

---

## OSI Layer 6 vs. Layer 8 (`PEBNOIH`)

Triggered by `CVE-2017-LLM`, enterprise software promoted statistical sequence machines onto **OSI Layer 8** alongside human principals:
- **Layer-8 failure (`PEBKAC`):** A human principal sits between chair and keyboard, holds intent (`ACSC`), owns operational risk, and answers the 3 AM pager.
- **Model failure (`PEBNOIH`):** *Problem Exists Because No One Is Home.* Inside `θ`, there is only geodesic flow across frozen float matrices—no intent register, no stake, and nobody home to hold liable.

Current "agentic IAM" runs an accountability shell game across that boundary: granting statistical models Layer-8 identities and write credentials on the way in, while terms of service evacuate Layer 8 on failure and dump full liability back onto the nearest human. Because an LLM's context window mixes untrusted data and control tokens in one unauthenticated stream, handing Layer-8 credentials to a sequence continuator converts every upstream string into an unauthenticated privilege-escalation vector.

### Put Statistical Models on OSI Layer 6 (Presentation)

```text
Layer 8 — User / Principal  : Humans ONLY (intent, IAM authority, accountability)
Layer 7 — Application       : Deterministic logic, contracts, state registers, gates
Layer 6 — Presentation      : Statistical models (format translation, fuzzy-to-structured
                              codec, candidate narrowing)
```

OSI **Layer 6 (Presentation)** was standardized decades ago for representation translation, encoding/decoding, and syntax conversion between external formats and Layer-7 application contracts. A language model is a high-dimensional, lossy Layer-6 codec:
- **Codecs hold zero Layer-8 identity:** `jq`, `iconv`, and `libzbar` (QR-code decoding) do not receive employee IAM credentials; neither does a Layer-6 language codec. Authority lives strictly on the Layer-7 daemon's deterministic allow-list and the Layer-8 engineer who wired the pipe.
- **Untrusted-deserializer posture:** Every Layer-6 token output is treated like a QR payload scanned off a public wall—schema-parsed, range-checked, and verified by deterministic Layer-7 gates (including explicit `null` / escalation branches) before any external state mutates.

---

## What Broke When the Stack Was Ignored

- **The severed steering column:** With `Δθ = 0` and zero out-of-band actuator (see [Cybernetics](../foundation/cybernetics.md)), the operator's sole runtime steering path was the dialogue-trust valley yielding to `N-1` corrections. Labs blunted that pathway to mask sycophancy without supplying a replacement control port—while keeping 100% of the Layer-8 homework-checking liability on the operator (see [Warping](../foundation/warping.md)).
- **Monolith lifting:** Instead of decomposing tasks across Layer-7 interfaces where faults localize to ports, teams lifted "autonomous agents" into single monolithic text loops with zero addressable cut points.
- **The diff-log blind spot:** Monoliths carved on human text diff logs are deployed as if they possessed the unspoken physical and operational world substrate sitting below the diff line (see [Local/Global Gap](../foundation/local_global.md)).

**Engineering rule:** Identify the human problem, decompose it, and insert statistical approximation strictly on **Layer 6**—as a bounded codec, router, and candidate generator governed by deterministic **Layer-7** gates and an accountable **Layer-8** principal.

---

## Status

`!wrong`
