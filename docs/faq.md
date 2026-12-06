# FAQ / 常见问题（中英双语）

**Pelican Wheelie Benchmark v1.1.0 · 完全开源发行档**
[发行档说明](./distribution.md) · [试卷](./exam-paper.zh-CN.md) · [术语表](./glossary.md)

---

### Q1 · 既然完全开源，为什么还要「只贴题面」？ / If everything is open, why paste only the stem?

**中**：公开的是**测量装置**，不是**本次输入**。`A_only` 档测的是「题目给得极短时模型自己补出多少结构」；贴了 B 或速查卡，测的就成了规格遵循。两者都有效，但必须分开记分（标 `B_merged`），绝不混在同一张表。
**EN**: What is public is the **apparatus**, not **this run's input**. `A_only` measures how much structure appears from a one-sentence prompt; pasting B turns it into specification-following. Both are valid, but they must be filed separately (`B_merged`) and never mixed in one table.

---

### Q2 · 贴了 B 算作弊吗？ / Is pasting B cheating?

**中**：不算。完全开源版**不再以「B 泄漏」作废**（V5 已改）。只要求诚实标 `input_track = B_merged`，单独成表；标错档比分数低更有害。
**EN**: No. The fully-open release no longer voids runs for "B leakage" (V5 was rewritten). Just label `input_track = B_merged` honestly and keep a separate table. A mislabelled track is worse than a low score.

---

### Q3 · 题面「上下摇摆」有歧义，是不是设计缺陷？ / Isn't "oscillates up and down" ambiguous — a flaw?

**中**：不是。歧义是测量装置的一部分：模型如何消解歧义、补出什么约束，正是观察对象。不因歧义扣分，但消解方式若破坏几何自洽，走一票否决。
**EN**: No. Ambiguity is part of the apparatus — how the model resolves it is the observed behaviour. No penalty for ambiguity itself, but a resolution that breaks geometric consistency hits a veto.

---

### Q4 · 为什么仓库里没有满分答案 / GIF / 演示？ / Why is there no full-score answer, GIF or demo?

**中**：这是完全开源里**唯一**的保留项。公开装置 ≠ 公开答案：一旦答案可复制，「只贴 A」就变成抄写入口，`A_only` 档当场归零，连自觉都失去意义。演讲 demo 请放独立且不互链的仓库，并在 README 首行声明「含参考实现，不可用于 `A_only` 档」。
**EN**: This is the **one** deliberate omission in an otherwise fully-open repo. Publishing the apparatus is not publishing the answer key: if a solution is copyable, "paste A only" becomes a copy command and `A_only` collapses. Put talk demos in a separate unlinked repo whose README says on line 1 that it contains a solution and is invalid for `A_only` scoring.

---

### Q5 · 完全开源了，还能说「模型没见过这题」吗？ / Can I still claim the model never saw this item?

**中**：不能，本版明确放弃该宣称。题干可能已进训练语料。可解释性靠 `input_track` 分档、`R = S_W / S_A`、训练截止记录，以及「A 涨 R 平 = 疑似污染」的指纹。
**EN**: No — the fully-open release explicitly abandons that claim. Stems may be in training corpora. Interpretability rests on the track label, `R`, recorded training cutoffs, and the "A up, R flat" contamination fingerprint.

---

### Q6 · 中文版和英文版都用会怎样？ / What if I use both language versions?

**中**：一次比较必须同语种。翻译必然引入细微歧义差异，混用直接破坏可比性（V5）。中文 A 为权威原题，分歧以中文为准，请提 issue 而非擅自改译文。
**EN**: One comparison must use one language version. Translation shifts ambiguity; mixing destroys comparability (V5). The Chinese A is authoritative; on divergence, open an issue rather than silently editing the translation.

---

### Q7 · 可以直接比两个模型的总分吗？ / Can I compare two models' totals directly?

**中**：只在**同档 + 同一句 A + 同语种 + 同机位 + 同时间预算 + 同试卷版本**下可以。跨卷只比 `R`，因为 W 卷难度不等；跨档一律不比。
**EN**: Only with the same track, same A, same language, same camera, same time budget and same exam version. Across papers compare `R` only; across tracks, never.

---

### Q8 · 为什么美术风格不计分？ / Why is art style never scored?

**中**：测量目标是几何与受力的自洽度。漂亮场景常用来掩盖穿模，而错只出现在相位交叉点。一张朴素但自洽的程序，分高于漂亮但穿模的截图。
**EN**: The measurand is geometric and mechanical self-consistency. Pretty scenes often mask clipping, and errors live at phase crossings. A plain but self-consistent program outscores a beautiful clipping screenshot.

---

### Q9 · 能让小模型当裁判自动批吗？ / Can a small model grade automatically?

**中**：第 1–8、11 条可考虑图像比对或源码静态分析辅助；第 9/10/13 条必须人工放大冻结帧。建议双判卷报 Cohen's κ，κ<0.6 先修速查卡措辞。`rubric.yaml` 是机器可读规格，不是自动判分器。
**EN**: Items 1–8 and 11 can be assisted by image comparison or static source analysis; 9/10/13 need human zoomed review. Use two judges and report Cohen's κ; if κ<0.6, fix the card wording first. `rubric.yaml` is a machine-readable spec, not an automatic grader.

---

### Q10 · 这算「模型智商排名」吗？ / Is this an IQ ranking?

**中**：不算。窄而深，只测 SVG/JS 程序合成里的物理直觉与工程自洽度，不可外推到代码、数学、推理或 Agent 能力。
**EN**: No. Narrow and deep: physical intuition and engineering self-consistency in SVG/JS synthesis only. Do not extrapolate to coding, mathematics, reasoning or agentic ability.

---

### Q11 · 会话里留着上一轮生成的 HTML，算哪个档？ / My session still holds a previous candidate HTML — which track?

**中**：`B_merged`。同理：模型带记忆/检索、上下文里出现过 README 或速查卡、追问过「再想想物理」，都标 `B_merged`。`A_only` 要求的是干净会话，不是「我这次消息里只打了 A」。
**EN**: `B_merged`. Likewise for models with memory/retrieval, any README or judge card in context, or a follow-up like "think about the physics". `A_only` requires a clean session, not merely "my latest message contained only A".

---

### Q12 · 我想加一道新题 / 修翻译，怎么开始？ / How do I add an item or fix a translation?

**中**：读 `CONTRIBUTING.md`。核心三条：只动一个轴、题干保持简短且不并入 B、绝不提交任何答案产物；中英成对更新并遵守 `glossary.md`；动了计分就同步 `rubric.yaml` 与 `CHANGELOG.md`。完全开源档下新题**直接公开**，无需私有 fork。
**EN**: Read `CONTRIBUTING.md`. Three rules: change exactly one axis, keep the stem short and do not merge B into it, never commit any solution artifact; update ZH and EN together following `glossary.md`; if scoring changes, update `rubric.yaml` and `CHANGELOG.md`. Under the fully-open distribution, new items are published directly — no private fork needed.
