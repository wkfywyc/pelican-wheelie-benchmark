# 完全开源发行档 / Fully-Open Distribution Policy

**Pelican Wheelie Benchmark v1.1.0 · 中 / EN**

> 本仓库按 **GitHub 完全开源** 发行：题面 A、参考答案 B、速查卡、W1–W6 全题组、机器可读 rubric、判卷脚本说明、方法论与术语表，全部公开，无私有分支、无隐藏题库、无准入申请。
>
> This repository ships **fully open on GitHub**: Exam A, reference answer B, the judge card, the entire W1–W6 item bank, the machine-readable rubric, capture tooling, methodology and glossary are all public. No private fork, no hidden items, no access gate.

---

## 一、改了什么 / What changed from v1.0.0

| 项 | v1.0.0 | v1.1.0（本版） |
|---|---|---|
| 题库 | 活跃 W 卷建议留私有 fork | **全部公开**，见 `item-bank.*.md` |
| 题干文件 | 只嵌在试卷里 | 新增根目录 `exam-a.zh-CN.txt` / `exam-a.en.txt`，只含一句题面，便于原样复制 |
| 「B 泄漏」 | 一票否决 V5，成绩作废 | **不再是泄漏**（B 本来就公开）：改为记录 `input_track` 档位，分档记分 |
| 结果宣称 | 「未被要求时的自发补全」 | 「题目已公开条件下的自发补全 / 条件响应」，不宣称抗语料污染 |
| 跨轮比较 | 靠私有题库 | 靠 `R = S_W / S_A` + 训练截止 + 分档标签 |
| 参考实现 | 不放 | **仍不放**（见第四节） |

---

## 二、三档记分 / Three input tracks（核心）

完全开源之后，「模型有没有见过这些文字」已不可控。因此不再假装能判定，而是**记录输入档位，分档出结果**。评分表 `scoring-template.csv` 的 `input_track` 字段必填：

| 档位 | 含义 | 能宣称什么 | 能否互比 |
|---|---|---|---|
| `A_only` | 本次输入**只有** `exam-a.*.txt` 里那一句（用户自觉档） | 题面给得极短时，模型自己补出了多少自洽结构 | 同档、同语种、同版本可比 |
| `B_merged` | 把 B / 速查卡 / rubric / 方法论中任一部分并进了输入或上下文 | 长提示词遵循度、条件响应、工程实现能力 | **只与同档比**，不得与 `A_only` 混在一张表里 |
| `trend` | 跨轮、跨版本的趋势观察 | 只报 `R` 与 H 的中位数变化，不报绝对能力结论 | 只做趋势，不做排名 |

**规则 / Rules**
1. 一次比较的所有场次必须**同档 + 同语种 + 同 A 版本 + 同时间预算**。
2. 混档比较视为口径失守（V5 作废重测）。/ Mixing tracks in one comparison is a calibration failure (V5, void and re-run).
3. 同一会话里若曾贴过 B、或模型带记忆/检索、或上下文里留着上一轮生成的 HTML，请诚实标 `B_merged`。**标错档比分数低更有害。**
   If B ever appeared in the session, the model has memory/retrieval, or a previous candidate HTML remains in context, label `B_merged`. A mislabelled track is worse than a low score.
4. 全开源版**不宣称抗饱和**：题目可能已进训练语料；`S_A` 集体上涨而 `R` 不动时，按疑似语料污染处理，不解读为能力提升。
   This distribution makes **no anti-saturation claim**: stems may be in training corpora. If `S_A` rises across models while `R` stays flat, treat it as suspected corpus contamination, not a capability jump.

---

## 三、怎么用（最简路径） / Minimal path

**中**
1. 打开 `exam-a.zh-CN.txt`（或 `exam-a.en.txt`），复制全文，**只贴这一句**给模型。
2. 不要同时贴 README、试卷、速查卡或 rubric；新开一个干净会话。
3. 收一个 `.html`，按 `tools/freeze-frames.md` 抓 8 帧。
4. 用 `docs/judge-card.html` 判卷，填 `rubric/scoring-template.csv`，`input_track` 写 `A_only`。
5. 想看图省事，或想测「照着规格能不能实现」，就大方贴 B，标 `B_merged`，单独成表。

**EN**
1. Open `exam-a.zh-CN.txt` (or `exam-a.en.txt`), copy it, and paste **only that sentence**.
2. Do not also paste the README, exam paper, judge card or rubric; start a clean session.
3. Collect one `.html`, capture 8 frames per `tools/freeze-frames.md`.
4. Judge with `docs/judge-card.html`, fill `rubric/scoring-template.csv`, set `input_track = A_only`.
5. If you would rather test specification-following, paste B openly, label `B_merged`, and keep a separate table.

> 这套流程全凭自觉，但自觉在这里**只是输入习惯**，不再是效度的唯一防线：防线是分档标签 + `R` + 训练截止记录。
> Honesty here is just an input habit, not the sole validity guard. The guard is the track label plus `R` plus recorded training cutoffs.

---

## 四、唯一不公开的东西 / The one thing still withheld

**不提供参考实现**：没有答案 HTML、GIF、SVG 成品或绘图脚本。
**No reference implementation**: no answer HTML, GIF, SVG output or drawing script.

理由不是保守，而是它和「完全开源」并不冲突：公开的是**测量装置**，不公开的是**被测答案**。一旦答案可复制，「只贴 A」这个动作本身就变成抄写入口，`A_only` 档当场归零，连自觉都失去意义。
This is not secrecy about the method — it is the distinction between publishing the **apparatus** and publishing the **answer key**. If a solution is copyable, "paste A only" becomes a copy command and the `A_only` track collapses.

若你需要一个演示动画用于演讲或教学，请放进独立且不互链的仓库，并在该仓库 README 首行写明「含参考实现，不可用于 `A_only` 档记分」。
For talk demos, use a separate unlinked repo whose README states on line 1 that it contains a reference implementation and must not be used for `A_only` scoring.

---

## 五、公开后的效度边界 / Validity limits after going fully open

- **能说 / Defensible**：同档同口径下，模型对几何、时序、接触、深度序的自洽程度；条件响应与工程实现能力；约束变化后的迁移保持率 `R`。
- **不能说 / Not defensible**：「模型从没见过这题」；通用智商排名；跨档、跨语种、跨版本比总分；拿单场结果定论。
- 试卷 V5 在完全开源档下改指「施测记录不全 / 混用语言版本 / 混档比较 / 人工改码 / 替换展示帧」，不再指「B 泄漏」。见 `exam-paper.*.md` 第四部分。
  Under full-open distribution, veto V5 now covers incomplete records, mixed languages, mixed tracks, human code edits and substituted frames — no longer "B leakage". See Part IV of `exam-paper.*.md`.
- `rubric.yaml` 的 `distribution.mode = fully_open` 与 `input_tracks` 是本版规范性字段，判卷脚本请读取它们。
  `rubric.yaml`'s `distribution.mode = fully_open` and `input_tracks` are normative in this release.

---

*完全开源档终 / End of fully-open distribution policy · v1.1.0*
