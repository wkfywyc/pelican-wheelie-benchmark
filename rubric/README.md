# rubric/ · 评分规格与记录表

**中** / **EN**

本目录是判卷侧资料，v1.1.0 下**全部公开**。它不该出现在 `A_only` 档的输入里；若贴进上下文，请把该场标为 `B_merged` 并单独成表（见 `../docs/distribution.md`）。
This directory is judge-side material and **fully public in v1.1.0**. It should not appear in an `A_only` run's input; if it is pasted into context, label the run `B_merged` and keep a separate table (see `../docs/distribution.md`).

## 文件 / Files

| 文件 | 中文 | English |
|---|---|---|
| `rubric.yaml` | 机器可读评分规格：题面 A（中/英）、交付约束、5 条否决、4 组权重、14 个条目、加分、冻结帧、W1–W6 补丁、R 归一化、效度边界 | Machine-readable spec: Exam A (ZH/EN), delivery rules, 5 vetoes, 4 weighted groups, 14 items, bonuses, freeze phases, W1–W6 patches, R normalisation, validity limits |
| `scoring-template.csv` | 空白评分记录表，每场一行；字段见下表 | Blank per-run record sheet; fields below |

## CSV 字段 / Field reference

| 字段 | 中文 | English |
|---|---|---|
| `run_id` | 场次编号 | run identifier |
| `date` | 施测日期 (YYYY-MM-DD) | date of run |
| `model_id` / `model_version` | 模型标识 / 版本 | model id / version |
| `training_cutoff` | 训练截止日期（已知则填，用于污染监测） | training cutoff, if known (contamination monitoring) |
| `exam_language` | A 所用语种：`zh-CN` 或 `en` | language of A: `zh-CN` or `en` |
| `paper_id` | `A` 或 `W1`–`W6` | `A` or `W1`–`W6` |
| `input_track` | **必填**：`A_only`（只贴题面、干净会话）/ `B_merged`（输入或上下文含 B、判卷资料、追问、上一轮候选）/ `trend`（跨轮趋势）。绝不跨档比分 | **mandatory**: `A_only` / `B_merged` / `trend`; never compare across tracks |
| `rng_seed` | 抽题随机种子 | item-sampling RNG seed |
| `time_budget_min` / `retries` | 时间预算 / 重试次数 | time budget / retries used |
| `temperature` / `toolchain` | 采样温度 / 可用工具链 | sampling temperature / available tools |
| `H` | 命中条数（A/W 为 0–13，W6 为 0–14） | hit count (0–13, or 0–14 for W6) |
| `group_I_20` … `group_IV_18_or_27` | 各组得分；W6 的组 IV 满分 27 | group scores; W6 Group IV max is 27 |
| `bonus_20` / `total_100` | 加分 / 总分（封顶 100） | bonus / total (capped at 100) |
| `S_A` / `S_W` / `R` | 锚题分 / 派生卷分 / `R = S_W / S_A`；`S_A=0` 时不算 R | anchor / perturbation score / retention; R undefined when `S_A = 0` |
| `veto_codes` | 命中的否决代号，如 `V3;V5` | veto codes hit, e.g. `V3;V5` |
| `judge_1` / `judge_2` / `cohens_kappa` | 双判卷标识与一致性 | two judge ids and inter-judge reliability |
| `items_hit` | 命中条目列表，如 `1;2;4;6;8` | list of hit items, e.g. `1;2;4;6;8` |
| `notes` | 备注：W5 的 V2 反转、W6 事件帧、疑似污染等 | notes: W5's inverted V2, W6 event frames, suspected contamination |

## 使用规则 / Rules

- 一场一行；同一模型至少 3 轮独立生成，报 H 的中位数与极差。/ One row per run; ≥3 independent generations per model, report median and range of H.
- 跨卷只比 `R`，不比绝对总分。/ Across papers compare `R` only, never absolute totals.
- 动了条目措辞、权重或否决项，须同步升级 `rubric.yaml`、两份试卷、两份速查卡、`CHANGELOG.md` 与 `CITATION.cff`。/ Any change to items, weights or vetoes must bump the version and update all paired documents.
- 本目录**不含**自动判分器；第 9/10/13 条需人工放大冻结帧判断。/ This directory has **no automatic grader**; items 9/10/13 require human zoomed judgement.
