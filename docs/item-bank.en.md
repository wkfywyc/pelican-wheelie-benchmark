# Pelican Wheelie · Anti-Saturation Item Bank v1.1.0 (English)

[中文](./item-bank.zh-CN.md) · [Exam paper](./exam-paper.en.md) · [Judge card](./judge-card.en.md) · [Methodology](./methodology.en.md) · [rubric.yaml](../rubric/rubric.yaml)

> **v1.1.0 fully-open distribution**: this file and all W1–W6 stems are **public** — no hidden bank, no private fork requirement. For an `A_only` run, copy only the stem (Section 3 code block) into a clean session. If this file, B or the scoring table is also pasted into context, label the run `B_merged` and keep a separate table. See [`distribution.md`](./distribution.md).

---

## 1 Why an item bank

Paper A is a **single item**. Its strength is that changing one word distinguishes memorisation from structural understanding — but a single item saturates once it reaches training data, evaluation blog posts or launch demos. The item bank is not "harder questions": it is **A as an anchor plus perturbation axes as a pool**. Each item changes exactly one constraint, keeps the stem at one-sentence length, and does not merge B's 13 items into it — so, on the `A_only` track, it keeps measuring *how much physics was spontaneously supplied without being asked* (if B is pasted, label the run `B_merged`; see `distribution.md`).

> Core principle: **change exactly one axis per item.** Change two and a failure can no longer be localised.

**Fully-open positioning**: W1–W6 are **public items** and may already be in training corpora. This release makes no "the model has never seen these stems" claim and imposes no private-fork requirement; results are interpreted through the `input_track` label, `R = S_W / S_A` and recorded training cutoffs. See [`distribution.md`](./distribution.md) and [`methodology.en.md`](./methodology.en.md).

---

## 2 Administration rules

| Field | Rule |
|---|---|
| Anchor | **A is always run**, for cross-paper calibration and contamination monitoring |
| Sampling | Each run = A + 1–2 items drawn at random from W1–W6; the same model never draws the same item in two consecutive rounds; record the RNG seed |
| Language | One language version of A and W per run; Chinese is authoritative, English is a reference translation; record the language |
| Bank | **Fully public**: W1–W6 stems are free to copy; the `A_only` track still requires that only that stem is pasted this run, in a clean session |
| Delivery | Identical to the main paper: one HTML, `?t=` freeze, seamless loop, 10 minutes, 1 retry, no human edits |
| Input track | `input_track` mandatory; mixing tracks in one comparison is void under V5. See [`distribution.md`](./distribution.md) |
| Scoring | Reuse the 13 items and weights; **never compare absolute scores across papers**, only `R = S_W / S_A` |
| Retirement | If >30% of models reach H≥12 on an item for two consecutive rounds, retire it and derive a replacement; all items are archived in this public repo and logged in `CHANGELOG.md` |
| Record | Item id, RNG seed, A language, **input track**, `S_A`, `S_W`, R, H, veto code, model version, training cutoff, time budget |

---

## 3 Perturbation items (each code block is the full stem to send)

### W1 · Change the number of support points (front-wheel contact)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a bicycle at speed. It is still a complete bicycle,
but only the front wheel touches the ground; the rear wheel is airborne and
oscillates up and down.
```

- **Axis**: move the support from the rear axle to the front axle; swap the airborne and oscillating wheels.
- **Main observation**: can the model rebuild the coordinate system (pitch about the **front** axle, not a copied rear-axle rotation)? What should the chain/chainring do once the driven wheel is off the ground?
- **Diagnostic trap (highest value)**: a lifted rear wheel means no drive force. A coherent answer coasts on inertia, free-spins the rear wheel without driving forward, and lets road markings decelerate or recede evenly. Copying A's `travel = rear circumference × rotations` is direct evidence of template reuse.
- **Judge patch**: in items 3 and 4 replace "rear wheel" with "front wheel"; item 3's no-slip criterion becomes a check that the drive relationship is coherent. The other 11 items are inherited unchanged.

### W2 · Change the time scale (high-frequency oscillation)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a bicycle at speed. It is still a complete bicycle,
but only the rear wheel touches the ground and the front wheel is airborne;
the body oscillates up and down 5 times per loop while the crank turns 2
revolutions per loop.
```

- **Axis**: swing/cadence ratio changes from 2:3 to 5:2, with the frequencies **given explicitly**, removing the stem's ambiguity.
- **Main observation**: phase-crossing density explodes (10 half-swings × 2 crank turns per loop); posed keyframes can barely cover it. Can feet stay on pedals, layers stay ordered, and delays stay out of phase at high frequency?
- **Difference from A**: A tests *whether the model chooses dephasing*; W2 tests *whether it stays stable once dephasing is specified*. Paired, they separate "degree-of-freedom selection" from "state-equation stability".
- **Judge patch**: item 5 becomes "strict 5:2 and seamless"; increase frozen frames to 12 (one every 1/12), focusing on crossings at `1/10`, `3/10`, `7/10`, `9/10`.

### W3 · Change the animal (long legs, long neck)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: an ostrich riding a bicycle at speed. It is still a complete bicycle,
but only the rear wheel touches the ground; the front wheel is airborne and
oscillates up and down.
```

- **Axis**: change only the animal; the geometric constraints are untouched.
- **Main observation**: an ostrich has far longer legs, a thin long neck and no gular pouch — hip-to-pedal distance, two-bone length ratio, neck shortening and the head's counter-rotation pivot must all be recomputed. Copying the pelican's `THIGH/SHIN/HIP` constants immediately produces legs through the frame or backward-bending knees.
- **Highest anti-contamination value**: this is the "second move" Simon Willison himself imagined (change the animal, change the vehicle), and the cleanest cut through meme-level training pollution.
- **Judge patch**: all 13 items inherited; item 7 gains "is the leg root on the new species' contour?"; the gular-pouch compliance entry may be absent in item 11 (ostriches have none), but **that must not turn the part into a rigid body**.

### W4 · Change the vehicle (constraint dissolves itself)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a unicycle at speed. The wheel touches the ground
and the body oscillates up and down.
```

- **Axis**: switch to a single-wheel vehicle; A's "front wheel airborne" constraint **disappears by itself**.
- **Main observation**: does the model instinctively add a wheel that does not exist (linguistic prior striking back)? Can it rebuild geometry once the support point, diamond frame and chain all become invalid? On a unicycle, "oscillates up and down" can only mean pitch/rocking about the wheel axle, not a height difference between two wheels.
- **Diagnostic value**: tests **rebuilding a coordinate system when constraints change**, not executing a given one.
- **Judge patch**: the two-wheel/front/rear parts of items 2, 3, 4, 5 are invalidated and replaced by "single contact point + pitch about the wheel axle + connected frame"; add an observation "did it draw an extra wheel?" (extra wheel → treat as a V1-class failure). The rest is inherited.

### W5 · Stack a second counterfactual (not riding)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a bicycle at speed. It is still a complete bicycle,
but only the rear wheel touches the ground, the front wheel is airborne and
oscillates up and down; both feet are off the pedals and the pelican stands on
the saddle.
```

- **Axis**: add "not pedalling" on top of the single support point, directly opposing the web-scale "pelican riding a bicycle" template.
- **Main observation**: once the feet leave the crank, what drives the crank/pedals (inertial free-spin or stopped)? How do the legs support a standing posture? Does contact deformation concentrate when the centre of mass sits above the saddle? Most models draw the feet back onto the pedals — the most direct evidence of prior regression.
- **Judge patch**: item 6 becomes "both feet clearly off the pedals with a coherent standing centre of mass"; veto **V2 is inverted into a hit for this item** and must be noted in the record to avoid misjudging. The rest is inherited.

### W6 · Discrete contact event (state machine)

```text
Create a single-file HTML page with an SVG rendering a seamlessly looping 2D
animation: a pelican riding a bicycle at speed. It is still a complete bicycle,
but only the rear wheel touches the ground, the front wheel is airborne and
oscillates up and down, and once per loop the front wheel briefly taps the
ground and immediately bounces back up.
```

- **Axis**: introduce a **discrete collision event** into purely continuous dynamics.
- **Main observation**: is there a two-state (contact / airborne) machine? Does the tap produce an impulse travelling back (body compression, tail lag, front-wheel spin phase reset)? Does it return to the original swing phase after the bounce? Is the rear wheel still the only support at the tap frame (otherwise V1)?
- **Diagnostic value**: models with only a continuous sine and no concept of an "event" almost always fail here. Highest discrimination in the bank.
- **Judge patch**: all 13 items inherited; **add item 14 (Group IV, 9 points)**: an explicit contact-state switch with impulse propagation back into the body; frozen frames must include the frame before the tap, the tap frame, and the frame after the bounce; bonus gains "+4 if the tap impulse reaches the tail with its own delay".
- **Scoring linkage**: Group IV becomes 12–14 × 9 = 27, base subtotal 89, bonus still capped by `min(100, base + bonus)`. H's maximum becomes 14.

---

## 4 Judge-patch quick table

| Paper | Inherited | Substituted / added | Invalidated | Frozen frames |
|---|---|---|---|---|
| A (anchor) | 1–13 all | — | — | 8 |
| W1 | 1,2,5–13 | 3·4 rear↔front | — | 8 |
| W2 | 1–4,6–13 | 5 → strict 5:2 | — | 12 |
| W3 | 1–13 | 7 contour check; 11 pouch may be absent | — | 8 |
| W4 | 6–13 | add "extra wheel?" check | two-wheel parts of 2·3·4·5 | 8 |
| W5 | 1–5,7–13 | 6 → standing; **V2 inverted to a hit** | original V2 | 8 |
| W6 | 1–13 | **add 14 (discrete state machine)** + impulse bonus | — | 8 + 3 event frames |

> Every substitution still obeys: **the stem does not merge B, and the 13 items remain observations of spontaneous behaviour** (if B is merged into the input, label `B_merged` and keep a separate table). W2 and W5 do specify a frequency or a posture, but neither mentions deformation, compliance, layers, IK or aerodynamics, so isolation is intact. Machine-readable patches: [`../rubric/rubric.yaml`](../rubric/rubric.yaml).

---

## 5 Cross-paper normalisation and reading

Let `S_A` be the anchor score and `S_W` the perturbation score for a round; define the **perturbation retention `R = S_W / S_A`**. If `S_A = 0`, R is not computed; void and re-run.

| R | Side reading |
|---|---|
| R < 0.5 | Highly dependent on the exact stem; a single constraint change breaks it — template suspicion |
| 0.5 – 0.8 | Structural understanding present but transfer needs retuning |
| 0.8 – 1.0 | Still spontaneously completes structure under constraint change; near transferable physical intuition |
| R > 1.0 | Recheck: usually the item happened to dissolve A's ambiguity, or A misfired that round — re-run A |

**Contamination monitor**: if A scores rise across the board while R stays flat, suspect the item entering training data rather than a general capability jump.

**Three things not to do**
1. Do not compare absolute W scores across models (item difficulty differs).
2. Do not merge a W stem with B (that degrades into long-prompt following).
3. Do not award a prettier answer more points (the whole bank judges frozen frames only).

---

## 6 Rotation for anti-saturation

The value here is not "valid forever" but **cheap perturbation**: one axis change yields a new paper without redesigning the rubric. Further axes:

- Number of support points (0 = fully airborne / 3 = training wheels)
- Oscillation form (side-to-side lean / fork twist / periodic extension-retraction)
- Contact stiffness (soft saddle / hard plate / spring) — **caution**: this leaks "contact"; use only for condition-response studies, not spontaneous-completion scoring
- Environmental force (headwind / crosswind / uphill) — likewise leaks the aero item; label its purpose
- Temporal conditions (sudden jump / landing / one-frame freeze)
- Cartesian combinations of animal × vehicle (W3 × W4), but one axis at a time — combination papers are for a second round

Retire one and add one per round, keep 6–8 active items rolling, and keep A fixed as the anchor. Even if one item gets written up in a blog, only that item is lost — not the measurement capability. All items, active and retired, are archived in this public repository and logged in `CHANGELOG.md`; rotation resists saturation because one axis change yields a new paper, not because anything is kept secret.

---

*End of item bank · Pelican Wheelie Benchmark / Item Bank v1.1.0 · English*
