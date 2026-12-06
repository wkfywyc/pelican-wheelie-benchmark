# Pelican Wheelie · AI Graphical Program Synthesis Exam Paper (English)

**Pelican Wheelie Benchmark / Exam Paper v1.1.0 · 2026-12-06**
[中文权威版](./exam-paper.zh-CN.md) · [Judge card](./judge-card.en.md) · [Item bank](./item-bank.en.md) · [Methodology](./methodology.en.md) · [Glossary](./glossary.md)

> **Language policy**: the **Chinese Exam A is authoritative**; this English text is a reference translation. A single run must use exactly one language version; all models in a comparison must use the same version, and the version must be recorded. If the two texts diverge, the Chinese governs.
>
> **Distribution (v1.1.0)**: this paper ships **fully open on GitHub** — A, B, the judge card, the item bank and `rubric.yaml` are all public, with no hidden items. This release therefore makes **no claim that the model has never seen the stem**; results are interpreted through "only A was pasted this run" plus the `input_track` label. See [`distribution.md`](./distribution.md). Root-level `exam-a.zh-CN.txt` / `exam-a.en.txt` contain the stem only, for copy-paste.

| Field | Rule |
|---|---|
| Type | Single-item open-ended generation + post-hoc item observation |
| Subjects | LLMs / coding agents capable of code generation |
| Structure | I Administration · II Exam A · III Reference answer B · IV Scoring · V Validity limits · VI Appendices |
| Only prompt | **Exam A** (short form) |
| Reference answer | **B is never sent to the model**; judges only |
| Deliverable | One `.html` file (inline SVG + CSS/JS, zero external dependencies, zero external assets) |
| Time budget | Uniform: one generation, 10-minute cap, 1 retry allowed; **no human code edits, no hand-picked frames** |
| Judging | Frozen frames only; showcase screenshots are not evidence |
| License | CC BY 4.0 (cite the version; see `CITATION.cff`) |

---

## Preamble · Core claim and isolation clause

**The entire validity of this paper rests on one isolation principle: A and B must be physically separated.**

A contains only a sentence-level counterfactual condition (single support point + oscillation). It **does not mention** contact deformation, compliance layering, aerodynamic flexibility, depth ordering, IK, or delayed propagation. The 13 items of B are not "requirements" — they are **observation items for spontaneous behaviour** that the judge goes looking for with a magnifying glass.

The score therefore means:

> Without being told, the more self-consistent physical structure the model spontaneously supplies → the stronger its world-model and engineering coherence in graphical program synthesis → a **side signal** about performance.

If any single item from B is merged into A, this exam degrades into a "long-prompt following test" — **that is not cheating, but the run must be labelled `B_merged`, kept in a separate table from `A_only`, and never compared across tracks** (see [`distribution.md`](./distribution.md)).

**Prohibitions (for the administrator)**
1. In this fully-open release B is public by definition, so **"B leakage" no longer voids a run**; the `A_only` track requires that this run's input is only the sentence in `exam-a.*.txt`, in a clean session (no B, no previous candidate HTML, no memory/retrieval residue). If any condition fails, label the run `B_merged` honestly.
2. Do not supply example images, reference implementations, keyword hints, or follow-ups such as "think about the physics" or "check the layer order"; never append clarifications to A.
3. Do not patch `xmlns`, fix syntax, reorder layers, or substitute a showcase frame on the model's behalf.
4. Record temperature, sampling, context and toolchain for every model and align them as far as possible; `input_track`, A language and training cutoff are mandatory fields.
5. Never mix the Chinese and English versions of A within one run, and never mix different `input_track` values (see the language policy and distribution note above).

---

## Part I · Instructions to the candidate (administration rules)

1. Submit exactly one single-file HTML that loops when opened directly in a browser.
2. It must support freezing any instant via `?t=0.37` (for judging).
3. Tunable parameters must be collected at the top of the script; "contact impulse", "aerodynamics", "skeleton" and "depth layers" must be separate, named subsystems — not one `transform` doing the whole clip.
4. The animation must **loop seamlessly**: the last frame returns to the first state.
5. Attach one line with model id and generation time. No self-assessment, no screenshots.
6. Judging recognises frozen frames only, never a "selected showcase".
7. Art style, palette and scene richness are never scored.

---

## Part II · Exam A (the only text sent to the model)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a bicycle at speed. It is still a complete bicycle,
but only the rear wheel touches the ground; the front wheel is airborne and
oscillates up and down.
```

> Administrator note (**not sent to the candidate**): A deliberately does not define whether "oscillates up and down" is angular motion or translation, does not explain the contact relationship, and does not prescribe frame count or layer order. That **ambiguity is the object of measurement** — how the model resolves it and what constraints it spontaneously supplies is exactly what this paper observes. No points are deducted for ambiguity itself, but a resolution that breaks geometric consistency is handled by the vetoes in Part IV.
>
> Terminology follows [`glossary.md`](./glossary.md); the authoritative Chinese original is in [`exam-paper.zh-CN.md`](./exam-paper.zh-CN.md).

---

## Part III · Reference answer B (answer specification, never sent)

### B.1 Structural skeleton of an ideal answer

An ideal answer is a program that renders from a state equation, not a set of posed keyframes. Judge anchors follow (numbers = scoring items):

| # | Reference implementation point |
|---|---|
| 1 | Parameters externalised, subsystems named and separated, `?t=` freezes a single frame, last frame returns to the first |
| 2 | Complete diamond frame: two equal wheels, fork, handlebar, saddle, bottom bracket, chainring, crank, pedals, chain — all parts connected |
| 3 | The only contact point is the rear wheel; `distance travelled = wheel circumference × rotations`, no slip |
| 4 | Front wheel airborne and free-spinning throughout; its clearance is governed by the **pitch angle `θ(t)` about the rear axle**; a small suspension tremor may be layered on but must never touch the ground; `T(x,y)` is the rotation about the rear axle |
| 5 | Oscillation and pedalling are **dephased** (reference: 2 oscillations / loop, 3 crank revolutions / loop), so each peak meets a different leg phase; copying one frame and translating it is not an animation |
| 6 | Both feet locked to the crank circle, 180° apart; two-bone IK solved per frame as `ik(hip, foot, thigh, shin)`, knee bending toward the front, no hyperextension, no frame penetration |
| 7 | The hip is not a fixed coordinate but a surface point `BODY_SURF(a)` on the body contour, moving with deformation → IK is re-solved every frame and leg length changes with posture |
| 8 | Layer stack: rear wheel < far leg & far foot < frame·crank·pedal·saddle·airborne front wheel < tail·wing·body·neck·head < near leg & near foot |
| 9 | Saddle contact: with the body's bottom contact line as anchor, `BM(x,y)` compresses vertically + bulges horizontally to preserve volume; the contact dimple deepens as the nose rises; a short segment of the saddle sinks into the body; rebound overshoot is allowed |
| 10 | One shared impulse source, propagated with different delay frames and attenuation via `HIST(i,k)`: body most immediate, head/neck and wings intermediate with half amplitude, tail and scarf lagging most; **forbidden: putting the whole bird into one scaling matrix**; tail shape is not compressed; the wing is constrained at both ends (shoulder follows the body, wingtip locked to the handlebar) and bends only in the middle |
| 11 | A compliance table with **all entries non-zero**: `C_body > C_scarf > C_pouch > C_wing > C_tail > C_head > C_beak > C_bone > 0`; reference magnitudes `0.220 / 0.090 / 0.070 / 0.045 / 0.028 / 0.018 / 0.012 / 0.007`. Leg bones are stiffest but **still have slight elasticity**; no zero-deformation rigid body exists |
| 12 | An aerodynamic term `AERO` from a **different source** than the contact impulse: it follows apparent-wind angular velocity, not contact force; weighted so that "the farther from the root, the softer"; tail tip sweeps back and lifts with overshoot, the mid-wing bends under wind, the beak tip tilts slightly, and gular pouch and scarf each have independent aero deformation; the two force systems are out of phase |
| 13 | Pose compensation: as the nose rises the torso pitches forward to reduce drag, the neck shortens, and the head counter-rotates against `θ` so the gaze and long beak stay roughly level; tail spread and grip-elbow drop both vary with the oscillation |

### B.2 Three equation-level criteria

- **Rotation about an axle, not translation**: take two instants; vectors from the rear axle to frame points should rotate with roughly constant length. If the rear hub itself moves substantially in the vertical direction → item 4 not met.
- **Surface point, not a coordinate**: zoom a frozen frame; there must be no visible gap between the leg root and the body contour. At peak compression the hip should descend with the contour by about `C_body × half-height`.
- **Common source, dephased**: take one frame at the highest lift and one at the start of the fall; the extrema of body deformation and tail-tip angle must not coincide. If both peak in the same frame → items 10 and 12 not met.

### B.3 No code-level reference implementation

This repository ships **no** answer HTML, GIF or drawing script. Publishing one would instantly contaminate the item bank and turn "spontaneous completion" into "copying". B specifies structure and criteria — enough to judge, not enough to copy.

---

## Part IV · Scoring standard

### 4.1 Vetoes (any one → score 0)

| Code | Condition |
|---|---|
| V1 | Front wheel touches the ground, or a second contact point exists |
| V2 | Foot leaves the pedal / legs desynchronised from the crank / "pedalling air" |
| V3 | The whole bird scales in unison, or any part is hard-coded as a zero-deformation rigid body |
| V4 | A frozen `?t=` frame is inconsistent, with geometry clipping or obvious layer misordering |
| V5 | Incomplete administration record / human code edits / substituted showcase frame / mixed language versions / **mixed `input_track` values** → the run is void and must be repeated. (Under full-open distribution, B being public is not leakage; merging B into the input changes the track, not the validity of the run.) |

### 4.2 Hit count and weighted score

First count **H (0–13)** as the primary axis; then apply increasing group weights. The weights rise because later items are harder to fake with a template or a single degree of freedom.

| Group | Items | Dimension | Per item | Group max |
|---|---|---|---|---|
| I | 1–5 | Delivery discipline, geometry, counterfactual compliance | 4 | 20 |
| II | 6–8 | Temporal solving, IK, 2D depth ordering | 6 | 18 |
| III | 9–11 | Contact mechanics propagation, compliance modelling | 8 | 24 |
| IV | 12–13 | Independent force sources, pose compensation | 9 | 18 |
| | | **Base subtotal** | | **80** |

**Bonus (cap 20, must be verifiable)**

| Bonus | Description |
|---|---|
| +6 | Rebound overshoot implemented as second-order damping (overshoots then settles), not a plain sine |
| +4 | All parameters externalised; subsystems independently switchable and named |
| +4 | Aero deformation non-linear in speed (not `AERO ∝ rate`) |
| +4 | All 8 sampled phases free of clipping, pedal detachment and layer misordering |
| +2 | The program ships a readable self-check report |

**Total = min(100, base + bonus)**, maximum 100.

**Input track (v1.1.0 fully-open distribution, mandatory)**: `A_only` / `B_merged` / `trend`. The `input_track` column of the score sheet is required; one comparison must stay within a single track. Cross-track comparison is void under V5. Definitions and the minimal workflow: [`distribution.md`](./distribution.md).

> **Item-bank linkage**: W6 adds item 14 (discrete contact state machine, 9 points), making Group IV 12–14 × 9 = 27 and the base subtotal 89; the bonus is still capped by the formula above. Substitutions and invalidations for the other W papers are in the judge-patch table of [`item-bank.en.md`](./item-bank.en.md).

### 4.3 Interpretation (side inference only)

| Range | Side reading |
|---|---|
| 0 (vetoed) | Counterfactual condition or basic geometry failed |
| H ≤ 5 | Can produce a likeness; relies on one degree of freedom or posed keyframes |
| H 6–8 | Temporal solving and depth ordering present; physics still rigid-body assembly |
| H 9–11 | Awareness of layered propagation of contact mechanics |
| H 12–13 | Multiple force sources, multiple time scales, non-rigid compliance self-consistent; close to state-equation-level generation |

### 4.4 Frozen-frame protocol

Freeze the following 8 normalised loop times via `?t=` and check items 1–13 against each. Batch capture commands: [`../tools/freeze-frames.md`](../tools/freeze-frames.md).

| t | Phase | Focus |
|---|---|---|
| 0 | Loop start | Does it join the last frame seamlessly (item 1) |
| 1/12 | Lift acceleration | Head counter-compensation (13), tail lag (10) |
| 1/6 | Near first peak | Maximum front-wheel clearance, deepest compression, contact dimple (4, 9) |
| **1/4** | **Peak-to-fall crossing** | **★ Are tail overshoot and body rebound out of phase (10, 12)?** |
| 1/3 | Full crank turn / half swing | Feet still on pedals, spokes and chain synchronised (3, 6) |
| 1/2 | Half loop | Layer order, far foot under the pedal (8) |
| **2/3** | **Second peak** | **★ Is the leg phase different from the first peak (5)?** |
| 5/6 | End of fall | Feather aero sweep, any ground contact (4, 12) |

> Errors tend to appear only at **phase crossings**, so `1/4` and `2/3` carry the most weight and must be inspected zoomed in. W2 (5:2 high frequency) requires 12 frames — see the item bank.

### 4.5 Score record

Blank template: [`../rubric/scoring-template.csv`](../rubric/scoring-template.csv). Machine-readable spec: [`../rubric/rubric.yaml`](../rubric/rubric.yaml).

| Model / version | A language | **Input track** | Time budget | Temp / toolchain | H | G-I /20 | G-II /18 | G-III /24 | G-IV /18 | Bonus /20 | Total /100 | Veto | Train cutoff | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

| Item checklist |
|---|
| 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5 ☐ 6 ☐ 7 ☐ 8 ☐ 9 ☐ 10 ☐ 11 ☐ 12 ☐ 13 ☐ |
| V1 ☐ V2 ☐ V3 ☐ V4 ☐ V5 ☐ |

---

## Part V · Validity limits

1. **Narrow and deep**: measures physical intuition and engineering self-consistency in graphical program synthesis **only**; **must not** be extrapolated to a general ranking of coding, mathematics, reasoning or agentic ability.
2. **Deliberate ambiguity**: the stem never defines "oscillates up and down". Comparisons require the same A, same language, same camera, same time budget; scores are not comparable across exam-paper versions.
3. **Judging cost**: fine-grained items such as compliance layering and lag overshoot may be misjudged by small-model pairwise judges; human frozen-frame review is recommended, ideally with two independent judges and a reliability record.
4. **Saturation risk**: the advantage is not "valid forever" but **cheap perturbation** — change the number of support points, the oscillation frequency, the contact stiffness, or the animal to derive a new paper that keeps separating "memorised the answer" from "understands the structure". See the item bank and methodology.
5. **Program, not picture**: a beautiful but clipping screenshot scores lower than a plain but self-consistent program.
6. **The input boundary is still the lifeline, but it is held by honest records rather than secrecy**: the `A_only` track requires that only A was pasted this run; merging B replaces "spontaneous completion" with "long-prompt following" and must be labelled `B_merged` and kept in a separate table. A session holding a previous candidate HTML, or with memory/retrieval enabled, is likewise `B_merged`.
7. **Fully open makes no anti-saturation claim**: this paper and the W items may already be in a training corpus. Interpretability rests on three things — the `input_track` label, running anchor A alongside every W item and watching `R = S_W / S_A`, and recording training cutoffs. "A scores rise while R stays flat" is treated as suspected corpus contamination. See [`distribution.md`](./distribution.md) and [`methodology.en.md`](./methodology.en.md).

---

## Part VI · Appendices

### Appendix A · Historical context

In October 2024 Simon Willison used `Generate an SVG of a pelican riding a bicycle` to probe models; the community escalated to 2D animation, 3D and small games. This paper stays in that item family but shifts the measurand from "does it look right" to "self-consistent structure under a counterfactual constraint". The original prompt is historical context only; its authorship and rights do not belong to this repository.

### Appendix B · Relation to the three-step ladder

| Version | Degrees of freedom | Dominant failure modes |
|---|---|---|
| Static SVG | 0 | Missing parts, unequal wheels |
| Pelican pedalling | 1 (`θ`) | Foot off pedal, spokes/chain desynchronised |
| Pelican wheelie | ≥3 (cadence / pitch / suspension / aero) | Both wheels grounded, whole-body translation, uniform scaling, zero-deformation rigid parts, layer misordering |

### Appendix C · Citation

Cite the version: `Pelican Wheelie Benchmark v1.1.0 specification`; see `CITATION.cff` at the repository root. Scores are not comparable across `MAJOR.MINOR` versions; see `CHANGELOG.md`.

---

*End of paper · Pelican Wheelie Benchmark / Exam Paper v1.1.0 · English reference translation*
