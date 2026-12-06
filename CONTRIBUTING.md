# Contributing / 贡献指南

Thank you for helping keep this benchmark honest. / 感谢帮忙守住这份测评的效度。

## The one rule above all others / 最高规则

**Never commit a reference implementation.** / **绝不提交参考实现。**

No answer HTML, no GIF, no SVG output, no drawing script, no "here is what a 100-point answer looks like" screenshot. Once a solution is public, the item measures copying instead of spontaneous structure-building. This applies to issues, PR descriptions, docs images and test fixtures alike.

不得提交答案 HTML、GIF、SVG 输出、绘图脚本或"满分答案长这样"的截图。一旦答案公开，题目测的就是抄写而非自发补全。issue、PR 描述、文档插图、测试夹具同样适用。

## What to contribute / 欢迎什么

| Priority / 优先级 | Contribution / 贡献 |
|---|---|
| ★★★ | New **single-axis perturbation** items (see below) / 新的**单轴扰动题** |
| ★★★ | Translations that obey `docs/glossary.md` / 遵循术语表的翻译 |
| ★★ | Frozen-phase edge cases where answers tend to break / 易穿帮的冻结相位用例 |
| ★★ | Inter-judge reliability data (two independent judges, same frames) / 双判卷一致性数据 |
| ★ | Tooling for frame capture / scoring sheets (judge-side only) / 判卷侧工具 |
| ✗ | Leaderboards, aggregated model rankings / 排行榜、模型汇总排名 |

## Adding a perturbation item / 新增扰动题

1. **Change exactly one axis.** Support point, frequency, animal, vehicle, contact state, posture, or environment — never two at once. If two change, a failure cannot be localised.
   只动**一个轴**：支撑点、频率、动物、载具、接触状态、姿态或环境，不得同时动两个，否则失守无法定位。
2. **Keep the stem to one or two sentences.** Never mention deformation, compliance, aerodynamics, IK, depth order, layering, or `?t=`. Those belong to B and are observation items, not requirements.
   题干保持一两句话。绝不提形变、柔度、气动、IK、深度序、图层或 `?t=`——那些属于 B，是观察项不是要求。
3. **State the diagnostic trap.** What does a template-copier get wrong? (Example: W1 moves the support to the front wheel, so a copied `distance = rear circumference × rotations` becomes physically impossible.)
   写清**诊断陷阱**：照模板的答案会错在哪。
4. **Provide a judge patch table.** Which of the 13 items are inherited, substituted, invalidated, or newly added (like W6's item 14). Include the scoring consequence if the base score changes.
   给出**判卷适配表**：13 条里哪些沿用、替换、失效、新增（如 W6 第 14 条），并写明基础分变化后的计分处理。
5. **Add freeze phases.** List the phases that must be captured, and mark the phase crossings — that is where errors hide.
   补冻结相位，并标出**相位交叉点**——错都藏在那里。
6. **Publish the stem openly.** v1.1.0 is fully open: add new stems to `docs/item-bank.*.md` (and the root `exam-a.*.txt` if it is a new Exam A), with a version and retirement note. No private fork is required. README should link to `exam-a.*.txt`, not embed the whole item bank.
   **题干直接公开**：v1.1.0 完全开源，新题干放 `docs/item-bank.*.md`（若是新 A 卷则同步 `exam-a.*.txt`），注明版本与退役状态。不要求私有 fork；README 只链到 `exam-a.*.txt`，不要内嵌整份题库。

## Language policy / 语言口径

- Chinese A is authoritative. English A is a reference translation. / 中文 A 权威，英文 A 对照。
- Every normative document ships in both languages: `*.zh-CN.md` and `*.en.md`. / 规范性文档必须中英成对。
- Terminology must follow `docs/glossary.md`; do not invent synonyms. / 术语遵循 `docs/glossary.md`，不得自造同义词。
- If you find a discrepancy between the two A texts, the Chinese governs — open an issue, do not silently "fix" the translation. / 两版 A 有分歧以中文为准，请提 issue，不要擅自改译文。

## Rubric changes / 评分细则变更

Any change to item wording, weights, vetoes or freeze phases bumps `MAJOR.MINOR` and requires `CHANGELOG.md`, `rubric.yaml`, both exam papers, both judge cards, and `CITATION.cff` to move together. Scores are not comparable across versions.

条目措辞、权重、否决项或冻结帧任一变动都要升 `MAJOR.MINOR`，并同步更新 `CHANGELOG.md`、`rubric.yaml`、两份试卷、两份速查卡和 `CITATION.cff`。跨版本分数不可比。

## PR checklist / PR 自查

- [ ] No solution artifact anywhere in the diff / diff 中无任何答案产物
- [ ] Exactly one perturbation axis changed / 只动了一个轴
- [ ] Stem stays short and does not merge B (if it does, label the track `B_merged`) / 题干保持简短、不并入 B（若并入须标 `B_merged` 档）
- [ ] ZH and EN versions both updated, item numbers aligned / 中英同步更新、编号对齐
- [ ] `rubric.yaml` updated if scoring changed / 计分有变则更新 `rubric.yaml`
- [ ] `CHANGELOG.md` entry added / 已写 CHANGELOG
