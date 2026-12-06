# Methodology · Why this exam measures anything

**Pelican Wheelie Benchmark / Methodology v1.1.0**
[中文](./methodology.zh-CN.md) · [Exam paper](./exam-paper.en.md) · [Item bank](./item-bank.en.md) · [Glossary](./glossary.md)

> This document explains the **measurement principle and its limits**. It is not administration guidance. Under v1.1.0 fully-open distribution this file is public; the `A_only` track requires that only `exam-a.*.txt` is pasted this run, and if this document or any judge-side material is in context, label `B_merged`. See [`distribution.md`](./distribution.md).

---

## 1 Where the signal actually comes from: input isolation

Most "did the model draw it right" evaluations measure **prompt compliance**: the prompt lists ten requirements, the model satisfies ten, and gets a high score. Such tests saturate as soon as they appear in a launch deck, because the ten requirements are themselves an answer outline.

This exam inverts that. A gives one counterfactual condition; the 13 items of B are **spontaneous behaviours the judge goes looking for**. Those items were not in this run's input, so hitting them cannot be compliance — it can only be the model judging, on its own, that this is how things should work.

> **v1.1.0 fully-open note**: "isolation" here means **isolation of this run's input and session context**, not secrecy of files. B and the item bank are public; the `A_only` track requires only that "just A was pasted, in a clean session", and uses `input_track` to file runs where B was pasted separately. See [`distribution.md`](./distribution.md).

The score therefore does **not** measure:
> ❌ Can the model follow a detailed specification?

It measures:
> ✅ Under insufficient information, how much self-consistent structure does the model's internal world model spontaneously supply?

That is the `A_only` track's only valid signal source. Merging any part of B into the input replaces the signal source — **not cheating, but the run must be labelled `B_merged`, kept in a separate table, and never compared with `A_only`** (mixing tracks is void under V5).

**Corollary**: the shorter the stem, the purer the signal. That is why A never defines whether "oscillates up and down" is angular or translational — ambiguity is not a defect, it is part of the apparatus.

---

## 2 Why a counterfactual constraint

Common sense says *a bicycle has two wheels on the ground*. A explicitly violates it: one support point, with the front wheel airborne yet still part of the same frame.

Following the prior can fake "draw a pelican on a bicycle"; overriding the prior is required for a wheelie. More importantly, single-point support turns the task into a **verifiable causal chain**:

```
pitch θ ↑ → saddle impulse ↑ → body anchored at contact line compresses → hip (surface point) moves
→ two-bone IK re-solved → head counter-rotates to hold gaze → tail lags with its own delay
→ apparent-wind angular velocity adds a separate aero deformation to feather tips
```

Every link can be judged independently in a frozen frame, so failures are **diagnosable**: two grounded wheels = geometry/prior failure; whole-bird uniform scaling = mechanical layering failure; foot off pedal = temporal solving failure; layer misordering = 2D depth understanding failure. Ordinary prompts fail as "a blob"; here you can locate which layer is missing.

---

## 3 From one degree of freedom to multiple time scales

| Version | State variables | Fakeable from one frame? |
|---|---|---|
| Static SVG | 0 | Yes |
| Pelican pedalling | `θ_cadence` (feet, crank, spokes, chain, road are all functions of it) | Yes — one correct frame makes the whole clip |
| Pelican wheelie | `θ_cadence` + `θ_pitch` + suspension phase + `AERO`, mutually dephased | Rarely |

The reference ratio in paper A is 2 oscillations per loop against 3 crank revolutions. The point is not aesthetics: dephasing makes **each peak meet a different leg phase**, so the cheapest cheat — copy one frame and translate it — fails immediately. The model must genuinely solve state over time.

Likewise the aero term must follow **apparent-wind angular velocity**, not contact force: only with two independent force sources can we speak of "one shared impulse propagated in layers + a separate force superimposed". If the two are in phase, items 10 and 12 both fail.

---

## 4 What "a side signal about performance" can and cannot claim

This is the phrase most easily overstated, so it must be pinned down.

**Defensible claims**
- Self-consistency of geometry, timing, contact and depth ordering **within SVG/JS program synthesis**;
- Ability to override linguistic priors under a counterfactual condition;
- Engineering habit of producing a **reproducible program** (`?t=` freeze) rather than a picked screenshot;
- Transfer retention `R` after a constraint change.

**Not defensible**
- A general ranking of intelligence, reasoning, mathematics, software engineering or agentic ability;
- Comparisons across exam versions, languages, time budgets or **input tracks**;
- "The model has never seen this stem" — explicitly abandoned in the fully-open release;
- Broad claims such as "this model understands physics better";
- Treating a single run as conclusive (generation is stochastic — use several rounds and report median and spread).

**Measurement note**: H (hit count) is the primary axis. The weighted score merely makes "harder-to-fake items are worth more" visible in a number. The 4/6/8/9 weights are a design choice, not empirically fitted coefficients; do not treat them as a statistically validated scale.

---

## 5 Contamination after going fully open

The v1.0.0 public-repo paradox was: **to resist saturation an item bank must stay unpublished; to be open source it must be published.** v1.1.0 simply picks the latter — publish everything — and then **changes what the results claim**, rather than pretending we can still assert the model never saw the stem.

What publication entails:
1. Stems A and W1–W6 enter crawl corpora → later models may memorise the wording;
2. If someone publishes a full-score implementation, the task instantly degrades into copying (hence this repository **still ships no reference implementation** — the one deliberate omission, see [`distribution.md`](./distribution.md));
3. A scores rise across the board while retention `R` stays flat — the fingerprint of contamination rather than capability gain.

**No secrecy, three honest records instead**

| Guard | Role |
|---|---|
| `input_track` (`A_only` / `B_merged` / `trend`) | Files "pasted only A" separately from "worked from the spec"; cross-track comparison is void under V5 |
| `R = S_W / S_A` (anchor A every round) | Absolute scores may be inflated by corpus exposure, but retention still separates "memorised the stem" from "can transfer" |
| `training_cutoff` + RNG seed | Makes "A up, R flat" recognisable as suspected corpus contamination rather than a capability jump |

This release therefore makes **no anti-saturation claim**. It claims only that scores remain comparable within the same track, language, version and budget, and that cross-round trends are read through R. Saturation resistance still comes from cheap single-axis perturbation: retire one, add one, and losing one item does not lose the apparatus.

**A second contamination vector is bilingualism itself.** The Chinese A is authoritative and the English A is a reference translation; translation inevitably introduces small differences in ambiguity. One comparison must therefore use a single language version and record it. This is not pedantry — mixing the two directly destroys comparability (V5).

---

## 6 Judge reliability and statistical practice

- Items 1/2/3/4/5/6/8/11 are fairly static and can be assisted by image comparison or static source analysis;
- Items 9/10/13 (contact deformation, dephasing, pose compensation) **require human judgement on zoomed frozen frames**; small-model pairwise judges are unreliable at this granularity;
- Use two independent judges per run and report Cohen's κ; if κ < 0.6, fix the judge-card wording before fixing any model scores;
- At least 3 independent generations per model; report median and range of H; a single high run does not count;
- If `S_A = 0`, R is not computed; void and re-run the round.

---

## 7 Seven common misuses

| Misuse | Consequence |
|---|---|
| Writing B's 13 items into the prompt while labelling `A_only` | Degrades to compliance testing while impersonating the spontaneous track; relabel `B_merged` and keep a separate table |
| Follow-ups like "think about the physics" | Human guidance injected; signal contaminated |
| Judging from selected screenshots | Errors live at phase crossings — frame-picking hides exactly those |
| Awarding points for prettier art | Irrelevant to the measurand; encourages scene clutter that masks clipping |
| Comparing totals across languages or versions | Different calibrations, meaningless numbers |
| Publishing results as an "IQ ranking" | Beyond validity limits |
| Publishing a full-score implementation | Item bank contaminated; exam stops working |

---

*End of methodology · v1.1.0 · English*
