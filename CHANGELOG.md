# Changelog / 更新日志

All notable changes to this specification are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow `MAJOR.MINOR.PATCH`; **scores are comparable only within one MAJOR.MINOR version**.

## [1.0.0] — 2026-12-06

### Added / 新增
- `docs/exam-paper.{zh-CN,en}.md` — Exam A, reference answer B (13 items), 5 veto conditions,
  weighted scoring, 8 frozen-phase protocol, validity limits.
- `docs/judge-card.{zh-CN,en}.md` + `docs/judge-card.html` — printable A4 quick reference with
  an EN/ZH switch.
- `docs/item-bank.{zh-CN,en}.md` — anchor A plus W1–W6 single-axis perturbations, judge-patch
  table, `R = S_W / S_A` normalisation, retirement and rotation rules.
- `docs/methodology.{zh-CN,en}.md` — why A/B isolation works, counterfactual constraints,
  dephasing, side-inference limits, and the public-repo contamination paradox.
- `docs/glossary.md` — normative bilingual terminology (both translations must obey it).
- `docs/faq.md` — bilingual FAQ.
- `rubric/rubric.yaml` — machine-readable items, groups, weights, vetoes, freeze phases and
  W1–W6 patches.
- `rubric/scoring-template.csv` — blank judge record.
- `tools/freeze-frames.md` — Playwright batch capture of `?t=` frames.
- GitHub infrastructure: bilingual READMEs, `LICENSE` (CC BY 4.0), `CITATION.cff`,
  `CONTRIBUTING.md`, `.gitignore`.

### Added in this release (deliberate omissions) / 本版刻意不含
- **No reference implementation** (no answer HTML, GIF or drawing script), to avoid contaminating
  the item bank. / **不提供任何参考实现**，避免污染题库。
- **No leaderboard**, no aggregated scores, no third-party results. / **无排行榜**、无汇总分数。
- **No automatic grader**; item 9/10/13 still require human frozen-frame judgement. /
  **无自动判分脚本**；第 9/10/13 条仍需人工冻结帧判断。

### Design decisions / 设计决定
- Chinese Exam A is authoritative; the English A is a reference translation. One run must use
  exactly one language version. / 中文 A 为权威原题，英文 A 为对照翻译；一次施测只用一种语言版本。
- W6 introduces item 14 (discrete contact state machine). Group IV then becomes 12–14 × 9 = 27,
  base score 89, and the +20 bonus is **capped so the total never exceeds 100**. /
  W6 新增第 14 条：组 IV 变 12–14 ×9＝27，基础分 89，加分封顶使总分不超过 100。
- Published W items are treated as public; serious evaluation should keep the active bank in a
  private fork. / 公开的 W 卷视为公开题；严肃评测应把活跃题库留在私有 fork。

## [1.1.0] — 2026-12-06 · 完全开源发行档 / Fully-open distribution

### Changed / 变更（口径变更，故升 MINOR）
- **Distribution mode `fully_open`**: all documents public — Exam A, reference answer B, judge card,
  the entire W1–W6 item bank, `rubric.yaml`, methodology, glossary, FAQ and tooling. No private fork,
  no hidden items, no access gate. / **全部公开**，取消私有 fork 与隐藏题库要求。
- **V5 rewritten**: "B leakage" no longer voids a run (B is public by definition). V5 now covers
  incomplete records, human edits, substituted frames, mixed languages and **mixed `input_track`**.
  Pasting B changes the track, not validity. / **V5 改写**：不再以「B 泄漏」作废；把 B 并入输入只改档位。
- **No anti-saturation claim**: this release explicitly abandons "the model has never seen the stem".
  Interpretability rests on `input_track`, `R = S_W / S_A` and `training_cutoff`; "A up, R flat" is
  treated as suspected corpus contamination. / **不宣称抗饱和**，靠分档、R 值与训练截止解释结果。
- Isolation language narrowed from "A/B file isolation" to **input isolation** (this run's input and
  session context), in `methodology.*.md` and `glossary.md`. / 「A/B 隔离」收窄为「输入隔离」。

### Added / 新增
- `exam-a.zh-CN.txt` / `exam-a.en.txt` — **Exam A only**, copy-paste ready, nothing else in the file.
  只有题面的纯文本，供原样复制。
- `docs/distribution.md` — fully-open policy, **three input tracks** (`A_only` / `B_merged` / `trend`),
  minimal workflow, the one deliberate omission, validity limits. / 完全开源发行档与三档记分。
- `rubric.yaml`: `distribution` block, `input_tracks` block, updated `validity_limits`.
- `rubric/scoring-template.csv`: new mandatory `input_track` column (29 columns).
- `docs/faq.md`: rewritten to 12 bilingual Q&As covering tracks, clean sessions and the open-repo claim.
- `docs/glossary.md`: 8 new normative terms (31–38).
- Both READMEs, both exam papers, both judge cards (MD + HTML), both item banks, both methodologies,
  `CONTRIBUTING.md`, `tools/freeze-frames.md`, `rubric/README.md` updated for the fully-open track model.

### Unchanged / 未变（重要）
- **13+1 items, group weights 4/6/8/9, 5 vetoes, 8 freeze phases, W1–W6 patches, scoring formula** —
  the rubric body is untouched. Scores are **not comparable** across 1.0.0 and 1.1.0 because the
  distribution claim and V5 changed. / 评分本体未变，但跨 1.0.0 / 1.1.0 分数不可比。
- **No reference implementation** remains the single deliberate omission: publishing the apparatus is
  not publishing the answer key. / **仍不放参考实现**，这是唯一保留项。

## [Unreleased] / 未发布
- Clarified `score_formula` wording (`group_scores` / `bonus_points`); no scoring change. /
  澄清 `score_formula` 术语（组得分 / 加分点），不改变任何计分结果。
- Corrected stale "contamination resistance" keyword in `CITATION.cff` to "contamination monitoring". /
  修正 `CITATION.cff` 中与完全开源档口径冲突的关键词。
- Inter-judge reliability template (Cohen's κ across two judges).
- Retired-item archive folder.
- Optional `schema/` JSON Schema validation for `rubric.yaml`.
