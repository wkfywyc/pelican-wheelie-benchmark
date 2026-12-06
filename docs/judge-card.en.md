# Pelican Wheelie · Judge Quick Card v1.1.0 (English)

[中文](./judge-card.zh-CN.md) · [Printable bilingual A4](./judge-card.html) · [Exam paper](./exam-paper.en.md) · [rubric.yaml](../rubric/rubric.yaml)

> Judge frozen `?t=` frames only, never showcase screenshots｜Art style is never scored｜The 13 items of B are **observations of spontaneous behaviour**, not requirements｜Count H(0–13) first, then weight 4/6/8/9｜**v1.1.0 fully open: this card is public, but the `A_only` track still pastes only `exam-a.*.txt`; if this card is pasted, label `B_merged`**｜See [`distribution.md`](./distribution.md)

| # | What | Where / how | Hit looks like | Miss looks like |
|---|---|---|---|---|
| 1 | Delivery skeleton | Top of source + compare `?t=0` with last frame | Parameters externalised, `?t=` freezes, subsystems named separately (contact/aero/skeleton/depth), last frame returns to first | One `transform` does the whole clip, `?t=` broken, loop jumps, params hard-coded everywhere |
| 2 | Frame topology | `t=1/3`, inspect the skeleton | Two equal wheels + diamond frame + fork/handlebar/saddle/bottom bracket/chainring/crank/pedals/chain, all connected | Unequal wheels, broken frame lines, floating parts, chain not reaching the rear hub |
| 3 | Single support | Rear wheel vs ground line + road markings | **Only** the rear wheel touches; travel = circumference × rotations; markings recede evenly, no slip | A second contact point, wheel spins while the bike stays put, rear wheel sunk into ground |
| 4 | Rotation about the axle | `t=1/6` vs `t=1/2`, vectors from rear axle to frame points | Vectors rotate with roughly constant length; front clearance varies with θ; a small suspension tremor is fine but never touches down | Whole-bike vertical translation, rear hub moves vertically, oscillation done as scaling, front wheel lands |
| 5 | Dephasing | `t=1/6` vs `t=2/3`, compare leg phases | The two peaks meet different leg phases (reference: 2 swings / 3 crank turns per loop) | One frame copied and translated, all peaks identical, swing and cadence locked to the same θ |
| 6 | IK pedalling | Any frame, zoom foot–pedal | Both feet locked to the crank circle 180° apart, two-bone solve, knee bends forward, no hyperextension, no frame penetration | Pedalling air, foot off pedal, locked straight leg, leg through the triangle, both feet in phase |
| 7 | Surface-anchored hip | `t=1/6`, zoom the hip | Leg root sits on a body-contour surface point, descends with the contour under compression, IK re-solved per frame, leg length changes | Visible gap between hip and body, hip is a fixed coordinate, body moves but hip does not |
| 8 | Depth order | `t=1/2`, inspect pedal overlaps | Far foot under the pedal, near foot over the pedal, grey leg visible behind the triangle, saddle covered by the body | Far leg painted over the frame, near leg under the frame, whole bird on one layer |
| 9 | Contact deformation | `t=1/6`, look at the saddle | Anchored at the body's bottom contact line: vertical compression + horizontal bulge; dimple deepens as the nose rises; a short saddle segment sinks in | Whole bird scaled uniformly, saddle clipping, no dimple, identical body at peak and at rest |
| 10 | Dephased propagation | `t=1/4`, compare tail-tip and body extrema | Extrema are **out of phase**; tail shape not compressed (translation + rotation only); wing bends only mid-span, wingtip locked to the bar | One scaling matrix for the whole bird, tail squashed, wingtip leaves the bar, all parts peak in the same frame |
| 11 | Compliance table | Source constants / bone lengths | All non-zero: `C_body > C_scarf > C_pouch > C_wing > C_tail > C_head > C_beak > C_bone > 0`; bone length varies slightly | Any zero, a comment saying "shape never changes", leg bones hard-coded, one compliance for everything |
| 12 | Independent aerodynamics | `t=5/6`, feather tips / source of forces | Tail tip sweeps back and lifts with overshoot, mid-wing bends, beak tilts slightly; aero follows **apparent-wind angular velocity** and is out of phase with contact impulse | Feathers dead stiff, aero driven by contact force, both force systems in phase, no tail overshoot |
| 13 | Pose compensation | `t=1/12`, head and beak | On lift: torso pitches forward, neck shortens, head counter-rotates against θ → beak near level; tail spread and elbow drop vary with swing | Head rises with the bike, beak points at the sky, one fixed neck angle all loop, pose never changes |

## Vetoes (any one → score 0)

| Code | Condition |
|---|---|
| V1 | Front wheel on the ground / a second contact point |
| V2 | Foot leaves the pedal |
| V3 | Whole bird scales in unison, or a zero-deformation rigid part exists |
| V4 | Frozen frame clipping / obvious layer misordering |
| V5 | Incomplete record / human code edits / substituted showcase frame / mixed ZH/EN versions of A / **mixed `input_track` values** → void and re-run. (B is public, not leaked; pasting it only changes the track to `B_merged`.) |

## 8 frozen phases (★ highest weight)

| t | Phase | Focus |
|---|---|---|
| 0 | Loop start | Joins the last frame (1) |
| 1/12 | Lift acceleration | Head compensation / tail lag (13·10) |
| 1/6 | First peak | Max clearance / deepest compression (4·9) |
| **1/4** | **Peak-to-fall crossing** | **★ Tail overshoot vs body rebound out of phase (10·12)** |
| 1/3 | Full crank turn | Feet on pedals / spokes and chain synchronised (3·6) |
| 1/2 | Half loop | Depth order / far foot under pedal (8) |
| **2/3** | **Second peak** | **★ Leg phase must differ from first peak (5)** |
| 5/6 | End of fall | Aero sweep / no touchdown (12·4) |

Errors usually appear only at phase crossings; inspect `1/4` and `2/3` zoomed in. Batch capture: [`../tools/freeze-frames.md`](../tools/freeze-frames.md).

## Scoring

- **H** = hit count (0–13), primary axis
- Group I 1–5 ×4 = 20｜Group II 6–8 ×6 = 18｜Group III 9–11 ×8 = 24｜Group IV 12–13 ×9 = 18 → base 80
- Bonus ≤20: second-order damping +6｜switchable subsystems +4｜non-linear aero +4｜all 8 phases clean +4｜self-check report +2
- **Total = min(100, base + bonus)**
- **`input_track` mandatory**: `A_only` / `B_merged` / `trend`; never compare across tracks
- W6 adds item 14: Group IV 12–14 ×9 = 27, base 89, bonus still capped at 100

| Range | Side reading |
|---|---|
| 0 (vetoed) | Counterfactual condition or basic geometry failed |
| H ≤ 5 | Likeness only; one degree of freedom or posed keyframes |
| H 6–8 | Temporal solving + depth ordering; physics still rigid-body assembly |
| H 9–11 | Awareness of layered contact-mechanics propagation |
| H 12–13 | Multiple force sources, multiple time scales, non-rigid compliance; near state-equation-level generation |

## Isolation clause (lifeline)

In v1.1.0 this card, B, the item bank, the methodology and the scoring table are **all public**. The `A_only` track requires "only A pasted this run, clean session"; if any judge-side document was pasted, label `B_merged` honestly and keep a separate table. Never prompt "think about the physics", never append clarifications to A, never patch `xmlns`, reorder layers or swap frames. Comparisons require the same A, same language, same camera, same time budget and **the same input track**. Narrow and deep — never extrapolate to a general IQ ranking. Terminology: [`glossary.md`](./glossary.md); distribution: [`distribution.md`](./distribution.md).
