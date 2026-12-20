# Pelican Wheelie Benchmark

A single-task, open-ended evaluation for **graphical program synthesis**. The model gets one counterfactual sentence and must spontaneously supply the structure: a pelican riding a bicycle at speed — a complete bicycle, but only the rear wheel touches the ground while the front wheel is airborne and oscillates up and down.

[中文说明](./README.zh-CN.md) · [Exam paper](./docs/exam-paper.en.md) · [Judge card](./docs/judge-card.en.md) · [Item bank W1–W6](./docs/item-bank.en.md) · [Methodology](./docs/methodology.en.md) · [Distribution policy](./docs/distribution.md) · [FAQ](./docs/faq.md)

**Version** v1.1.0 (fully-open distribution) · **License** [CC BY 4.0](./LICENSE) · **Status** public specification and teaching tool, **not a leaderboard**

---

## In one minute

| Question | Answer |
|---|---|
| What does the model receive? | One sentence, verbatim from [`exam-a.en.txt`](./exam-a.en.txt); attach nothing else |
| What do we collect? | Exactly one single-file `.html` containing a looping SVG animation |
| How is it judged? | 13 observation items (W6 adds a 14th scored item), 5 veto conditions, 8 frozen frames, by a human judge |
| How are runs compared? | Same track (`input_track`), language, paper version and time budget only; never across tracks |
| How open is it? | Exam A, reference answer B, the full item bank, rubric and methodology are all public; **no reference implementation** |

## Why "wheelie"

The original meme (Simon Willison, 2024) has been circulating in talks, blog posts and demos for two years; a static pelican-on-bicycle SVG is thoroughly saturated. This benchmark keeps the original task and **changes one constraint**. Perturbing it is cheap, templated answers rarely survive, and failures stay diagnosable:

| Variant | What it actually tests | Beatable by memorisation? |
|---|---|---|
| Static pelican-on-bicycle SVG | Visual recall of parts | Yes, heavily saturated |
| Pelican **pedalling** | One coupled variable driving feet, crank, spokes and chain | Half — one variable locks the whole clip |
| Pelican **wheelie** | Single support point, torque, impulse propagation, compliance layering, depth ordering | Rarely |

The `A_only` track asks: *given only a counterfactual constraint, how much self-consistent structure does the model spontaneously supply?* Because the repository is fully open, this release makes **no claim that the model has never seen the stem**; interpretability comes from honest track labels, not from withholding files.

## Quick start (5 minutes)

1. Copy the entire single sentence from [`exam-a.en.txt`](./exam-a.en.txt) (or Chinese [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt)) into a clean session. Do not attach the README, exam paper or judge card.
2. Collect exactly one `.html`. Record model id, version, temperature, available tools, wall-clock time and known training cutoff.
3. Capture 8 frozen frames following [`tools/freeze-frames.md`](./tools/freeze-frames.md) — never use hand-picked showcase frames.
4. Score with the printable [`judge-card.html`](./docs/judge-card.html) or [`rubric.yaml`](./rubric/rubric.yaml).
5. Fill in [`scoring-template.csv`](./rubric/scoring-template.csv) and set `input_track = A_only`.

**Hard rules**: one generation, 10-minute budget, one retry; no human code edits, no `xmlns` patches, no substituted frames; judge frozen frames only; art style is never scored.

If you paste reference answer B instead (perfectly fine — it tests specification-following), label the run `B_merged` and keep it in a **separate table**. Never mix it with `A_only`.

## Scoring and input tracks

The machine-readable specification is [`rubric/rubric.yaml`](./rubric/rubric.yaml): 13+1 observation items, group weights 4 / 6 / 8 / 9, 5 veto conditions and 8 freeze phases. Field reference: [`rubric/README.md`](./rubric/README.md).

| Track `input_track` | Meaning | What it can claim |
|---|---|---|
| `A_only` | Input contains **only** the Exam A sentence | Self-supplied structure under a short stem |
| `B_merged` | B, judge card, rubric or methodology entered the input/context | Specification-following and conditional response |
| `trend` | Cross-round, cross-version trend observation | `R` and median shifts only; no ranking |

Rule: every run in one comparison must share the same track, language, paper version and time budget. **Mixing tracks is a calibration failure (V5, void and re-run).** If B ever appeared in the session, the model has memory/retrieval, or a previous HTML remains in context, honestly label `B_merged` — a mislabelled track is worse than a low score.

## What full openness means here

Every document is public: Exam A, reference answer B, all observation items, the W1–W6 item bank, judge tooling, methodology and glossary. No private fork, no hidden items, no access gate.

- **No anti-saturation claim**: stems may be in training corpora. If `S_A` rises across models while `R = S_W / S_A` stays flat, treat it as suspected corpus contamination, not a capability jump.
- **No reference implementation**: no answer HTML, GIF, SVG output or drawing script. We publish the **apparatus**, not the **answer key** — a copyable solution turns "paste A only" into a copy command and collapses the `A_only` track. For talk demos, use a separate unlinked repo whose README states on line 1 that it contains a solution and is invalid for `A_only` scoring.
- **No cross-track comparison**: scores are not comparable across paper versions, languages or input tracks.

## Language policy

The **Chinese Exam A is authoritative**; the English A is a reference translation for international replication. A run must use exactly one language version, and all models in a comparison must use the same version, recorded in the score sheet. Never mix versions or append clarifications to A. If the two diverge, the Chinese governs — please file an issue. Terminology follows [`docs/glossary.md`](./docs/glossary.md).

## Repository layout

```
pelican-wheelie-benchmark/
├── README.md / README.zh-CN.md        this document, EN / ZH
├── exam-a.en.txt / exam-a.zh-CN.txt   ★ Exam A ONLY, copy-paste as-is
├── LICENSE                            CC BY 4.0
├── CITATION.cff                       citation metadata
├── CHANGELOG.md                       versions and score comparability
├── CONTRIBUTING.md                    contribution guide
├── docs/
│   ├── distribution.md                fully-open policy and three input tracks
│   ├── exam-paper.{en,zh-CN}.md       Exam A + reference B + scoring and validity
│   ├── judge-card.{en,zh-CN}.md       one-page A4 quick reference (plain text)
│   ├── judge-card.html                printable A4 card with EN/ZH switch
│   ├── item-bank.{en,zh-CN}.md        anchor A + W1–W6 single-axis perturbations
│   ├── methodology.{en,zh-CN}.md      measurement principle, R-ratio, validity
│   ├── glossary.md                    normative bilingual terminology
│   └── faq.md                         bilingual FAQ
├── rubric/
│   ├── rubric.yaml                    machine-readable scoring specification
│   ├── scoring-template.csv           blank judge record (includes input_track)
│   └── README.md                      field reference
└── tools/
    └── freeze-frames.md               batch-capture `?t=` frames with Playwright
```

## Scope

**Narrow and deep.** Measures physical intuition and engineering self-consistency in SVG/JS program synthesis. It is not a general IQ ranking and must not be extrapolated to coding, mathematics, reasoning or agentic ability; a single run cannot support a conclusion.

## Contributing and citation

New single-axis perturbations, translations, freeze-phase edge cases and independent judge-reliability data are especially welcome — see [`CONTRIBUTING.md`](./CONTRIBUTING.md). Cite [`CITATION.cff`](./CITATION.cff) with the version: the distribution policy and V5 changed between 1.0.0 and 1.1.0, so scores are not comparable.
