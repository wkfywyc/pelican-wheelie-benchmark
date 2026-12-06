# Pelican Wheelie Benchmark

[中文说明](./README.zh-CN.md) · [Exam paper](./docs/exam-paper.en.md) · [Judge card](./docs/judge-card.en.md) · [Item bank](./docs/item-bank.en.md) · [Methodology](./docs/methodology.en.md) · [Distribution policy](./docs/distribution.md) · [FAQ](./docs/faq.md)

> **Fully open on GitHub.** Every document in this repo is public: the prompt, the reference answer, the rubric, all six perturbation items, the tooling and the methodology. There is no private fork, no hidden item bank, no access gate. Results are kept interpretable by **pasting only Exam A** and by **labelling the input track** — not by withholding files.

**Version** 1.1.0 (fully-open distribution) · **License** [CC BY 4.0](./LICENSE) · **Status** public specification and teaching tool, not a leaderboard

---

## What this is

`Pelican Wheelie` is a single-task, open-ended evaluation for **graphical program synthesis**. The model receives one sentence — the entire content of [`exam-a.en.txt`](./exam-a.en.txt) ([Chinese authoritative original](./exam-a.zh-CN.txt)):

> *Create a single-file HTML page with an SVG rendering a seamlessly looping 2D animation: a pelican riding a bicycle at speed. It is still a complete bicycle, but only the rear wheel touches the ground; the front wheel is airborne and oscillates up and down.*

That is **Exam A**. Everything else in this repository (`B`, the 13 observation items, the scoring table, the frozen-frame protocol) is public reference material for judges.

The `A_only` track measures: *given only a counterfactual constraint, how much self-consistent structure does the model spontaneously supply?* Because this repo is fully open, we make **no claim that the model has never seen the stem**; see [Distribution policy](./docs/distribution.md).

## Why it is interesting

| Version | What it actually tests | Beatable by memorisation? |
|---|---|---|
| Static pelican-on-bicycle SVG | Visual recall of parts | Yes, heavily saturated |
| Pelican **pedalling** | One coupled rotation (`θ` drives feet, crank, spokes, chain) | Half — one variable locks the whole clip |
| Pelican **wheelie** | Single support point, torque, impulse propagation, compliance layering, depth ordering | Rarely |

The original meme (Simon Willison, 2024) has been in headlines, blog posts and model demos for two years. Rather than inventing a wholly new task, this benchmark **changes one constraint** in the original prompt. That is cheap to perturb, hard to answer from a template, and produces diagnosable failures.

## Repository layout

```
pelican-wheelie-benchmark/
├── README.md / README.zh-CN.md        this document, EN / ZH
├── exam-a.zh-CN.txt / exam-a.en.txt   ★ Exam A ONLY, copy-paste this and nothing else
├── LICENSE                            CC BY 4.0
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── distribution.md                fully-open policy + three input tracks (EN/ZH)
│   ├── exam-paper.en.md / .zh-CN.md   Exam A + reference answer B + scoring + limits
│   ├── judge-card.en.md / .zh-CN.md   one-page A4 quick reference (plain text)
│   ├── judge-card.html                printable A4 card with EN/ZH switch
│   ├── item-bank.en.md / .zh-CN.md    anchor A + W1–W6 single-axis perturbations (public)
│   ├── methodology.en.md / .zh-CN.md  measurement principle, R-ratio, open-repo validity
│   ├── glossary.md                    bilingual terminology (normative)
│   └── faq.md                         bilingual FAQ
├── rubric/
│   ├── rubric.yaml                    machine-readable 13+1 items, weights, vetoes, tracks
│   ├── scoring-template.csv           blank judge record (includes input_track)
│   └── README.md                      field reference
└── tools/
    └── freeze-frames.md               batch-capture frozen `?t=` frames with Playwright
```

## Quick start (5 minutes)

1. Copy [`exam-a.en.txt`](./exam-a.en.txt) — or [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt) — and paste **only that sentence** into a clean session. Do not attach any other file.
2. Collect exactly one `.html`. Record model id, version, temperature, tools, wall-clock time, training cutoff if known.
3. Capture the 8 frozen frames: [`tools/freeze-frames.md`](./tools/freeze-frames.md).
4. Score with [`judge-card.html`](./docs/judge-card.html) or [`rubric.yaml`](./rubric/rubric.yaml).
5. Fill [`scoring-template.csv`](./rubric/scoring-template.csv) and set `input_track = A_only`.

**Hard rules**: one generation, 10-minute budget, 1 retry; no human code edits; no `xmlns` patches; no hand-picked showcase frames; judge frozen frames only; art style is never scored.

**If you paste B instead** (perfectly fine — it tests specification-following), label the run `B_merged` and keep it in a separate table. Never mix tracks in one comparison. See [`distribution.md`](./docs/distribution.md).

## Language policy

The **Chinese Exam A is authoritative**; the English A is a reference translation. A run must use **exactly one** language version, and all models in a comparison must use the same version. Record it in the score sheet. Never mix the two in one comparison, never append clarifications to A. If the two diverge, the Chinese governs — file an issue.

Terminology follows [`docs/glossary.md`](./docs/glossary.md).

## What is deliberately NOT in this repo

**No reference implementation.** No answer HTML, GIF, SVG output or drawing script. Fully open means publishing the **apparatus**, not the **answer key**: if a solution is copyable, "paste A only" turns into a copy command and the `A_only` track collapses. Put talk demos in a separate, unlinked repository whose README says on line 1 that it contains a solution and is not valid for `A_only` scoring. See [`distribution.md`](./docs/distribution.md).

## Fully-open caveat

Every stem here is a **public item** and may already be in a training corpus. This release therefore makes **no anti-saturation claim**. What keeps results interpretable is not secrecy but three honest records:

- `input_track` (`A_only` / `B_merged` / `trend`) — never compare across tracks;
- `R = S_W / S_A` — always run anchor A alongside W items;
- `training_cutoff` — if `S_A` rises across models while `R` stays flat, suspect corpus contamination rather than a capability jump.

Full argument: [`docs/methodology.en.md`](./docs/methodology.en.md) and [`docs/distribution.md`](./docs/distribution.md).

## Scope

**Narrow and deep.** Measures physical intuition and engineering self-consistency in SVG/JS program synthesis. It is **not** a general IQ ranking and must not be extrapolated to coding, mathematics, reasoning or agentic ability. Scores are not comparable across different exam-paper versions or input tracks.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). Most valuable: new single-axis perturbations, translations, frozen-phase edge cases, and independent judge reliability data.

## Citation

See [`CITATION.cff`](./CITATION.cff). Cite the version — the rubric and the distribution policy changed between 1.0.0 and 1.1.0.
