# 鹈鹕飙车测评 · Pelican Wheelie Benchmark

一个面向**图形程序合成**的单题开放式评测：只给模型一句反事实约束，看它能否自发补出一辆自洽的自行车动画——一只鹈鹕骑着飙车，整车完整，但只有后轮着地，前轮腾空且上下摇摆。

[English](./README.md) · [试题与评分标准](./docs/exam-paper.zh-CN.md) · [判卷速查卡](./docs/judge-card.zh-CN.md) · [题组 W1–W6](./docs/item-bank.zh-CN.md) · [方法论](./docs/methodology.zh-CN.md) · [发行政策](./docs/distribution.md) · [FAQ](./docs/faq.md)

**版本** v1.1.0（完全开源发行档） · **许可** [CC BY 4.0](./LICENSE) · **定位** 公开规范与教学工具，**不是排行榜**

---

## 一分钟看懂

| 问题 | 回答 |
|---|---|
| 给模型什么？ | 一句话，全文见 [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt)，复制时不要附加任何其它文件 |
| 收什么？ | 且只收一个单文件 `.html`，内含 SVG 循环动画 |
| 怎么判？ | 13 条观察项（W6 另加第 14 条计分项），5 项否决条件，8 个冻结帧，人工判卷 |
| 怎么比？ | 必须同档（`input_track`）、同语种、同试卷版本、同时间预算；不跨档比较 |
| 开源到什么程度？ | 题面、参考答案 B、全部题组、rubric、方法论全部公开；**唯独不提供参考实现** |

## 为什么是“飙车”

原题梗（Simon Willison，2024）已在发布会、博客与 demo 中传播两年，静态“鹈鹕骑车”早已被模板饱和。本测评不另起炉灶，只在原题上**改一个约束**，扰动成本极低，但模板很难蒙对：

| 任务版本 | 真正考什么 | 靠背答案能过吗 |
|---|---|---|
| 静态鹈鹕骑车 SVG | 零件外观的记忆 | 能，且已饱和 |
| 鹈鹕**蹬车** | 一个耦合转动变量同时驱动脚、曲柄、辐条、链条 | 半能，一个变量锁死全片 |
| 鹈鹕**飙车** | 单点支撑、力矩、冲量传播、柔度分层、深度序 | 基本不能 |

`A_only` 档测的是：**只给一个反事实约束，模型自发补全了多少自洽结构**。由于仓库完全开源，本版**不宣称模型没见过这道题**——可解释性来自分档记录，而不是隐藏文件。

## 快速开始（5 分钟）

1. 复制 [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt)（或英文 [`exam-a.en.txt`](./exam-a.en.txt)）的**全部一句**，贴进一个干净会话；不要附 README、试卷或判卷卡。
2. 收且只收一个 `.html`。记录模型标识、版本、温度、可用工具、耗时、已知训练截止日期。
3. 按 [`tools/freeze-frames.md`](./tools/freeze-frames.md) 抓取 8 个冻结帧（不要用模型自己挑的展示帧）。
4. 用可打印的 [`judge-card.html`](./docs/judge-card.html) 或 [`rubric.yaml`](./rubric/rubric.yaml) 逐项打分。
5. 填写 [`scoring-template.csv`](./rubric/scoring-template.csv)，并设 `input_track = A_only`。

**硬规则**：单次生成、10 分钟上限、允许 1 次重试；禁止人工改码、禁止补 `xmlns`、禁止替换展示帧；只认冻结帧；美术风格一律不计分。

若你选择贴出参考答案 B（完全允许，那测的是规格遵循度），请标 `B_merged` 并**单独成表**，切勿与 `A_only` 混在一起比分。

## 记分与三档输入

评分细则由 [`rubric/rubric.yaml`](./rubric/rubric.yaml) 定义：13+1 条观察项，组权重 4 / 6 / 8 / 9，5 项否决条件，8 个冻结相位；字段说明见 [`rubric/README.md`](./rubric/README.md)。

| 档位 `input_track` | 含义 | 能宣称什么 |
|---|---|---|
| `A_only` | 本次输入**只有**试题 A 那一句 | 短题面下自发补全的自洽结构 |
| `B_merged` | B / 速查卡 / rubric / 方法论中任一内容进入输入或上下文 | 长提示词遵循度与条件响应 |
| `trend` | 跨轮、跨版本趋势观察 | 只报 `R` 与中位数变化，不做排名 |

规则：同一次比较必须同档、同语种、同版本、同预算；**混档视为口径失守（V5 作废重测）**。同一会话曾贴过 B、带记忆/检索、或上下文残留上一轮 HTML，都请诚实标 `B_merged`——标错档比低分更有害。

## 完全开源的边界

本仓库所有文档一律公开：试题 A、参考答案 B、13 条观察项、W1–W6 全题组、判卷工具、方法论与术语表，无私有分支、无隐藏题库、无准入申请。

- **不宣称抗饱和**：题目可能已进入训练语料。若 `S_A` 集体上涨而 `R = S_W / S_A` 不动，按疑似语料污染处理，而非能力跃升。
- **不提供参考实现**：没有答案 HTML、GIF、SVG 成品或绘图脚本。公开的是**测量装置**，不是**答案**；一旦答案可复制，`A_only` 档当场归零。需要演讲 demo 请放在独立且不互链的仓库，并在其 README 首行声明“含参考实现，不可用于 `A_only` 记分”。
- **不跨口径比较**：分数不可跨试卷版本、跨语种、跨输入档位直接比较。

## 语言口径

**中文试题 A 为权威原题**，英文 A 是供国际复现的对照翻译。一次施测只能用一种语言版本，横向比较的所有模型必须用同一版本，并记入评分表。不得混用两版，也不得给 A 追加任何澄清；两版若有歧义，以中文为准并提 issue。术语统一遵循 [`docs/glossary.md`](./docs/glossary.md)。

## 仓库目录

```
pelican-wheelie-benchmark/
├── README.md / README.zh-CN.md        本说明（英 / 中）
├── exam-a.zh-CN.txt / exam-a.en.txt   ★ 只有试题 A，原样复制
├── LICENSE                            CC BY 4.0
├── CITATION.cff                       引用信息
├── CHANGELOG.md                       版本变更与可比性说明
├── CONTRIBUTING.md                    贡献指南
├── docs/
│   ├── distribution.md                完全开源政策、三档记分
│   ├── exam-paper.{zh-CN,en}.md       试题 A + 参考答案 B + 评分与效度边界
│   ├── judge-card.{zh-CN,en}.md       一页 A4 速查卡（纯文本）
│   ├── judge-card.html                可打印 A4 卡，带中英切换
│   ├── item-bank.{zh-CN,en}.md        锚题 A + W1–W6 单轴扰动卷
│   ├── methodology.{zh-CN,en}.md      测量原理、R 值、开源后的效度
│   ├── glossary.md                    中英术语对照（规范性）
│   └── faq.md                         中英 FAQ
├── rubric/
│   ├── rubric.yaml                    机器可读评分细则
│   ├── scoring-template.csv           空白评分记录表（含 input_track）
│   └── README.md                      字段说明
└── tools/
    └── freeze-frames.md               用 Playwright 批量抓 `?t=` 冻结帧
```

## 适用范围

**窄而深**：只测 SVG/JS 程序合成中的物理直觉与工程自洽度。不可外推为通用智商排名，也不可外推到代码、数学、推理或 Agent 能力；单场结果不足以定论。

## 贡献与引用

欢迎新的单轴扰动题、翻译、冻结相位边界用例与独立判卷一致性数据，见 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。引用请见 [`CITATION.cff`](./CITATION.cff)，并注明版本——1.0.0 与 1.1.0 的发行口径和 V5 已变化，分数不可比。
