# 鹈鹕飙车测评 · Pelican Wheelie Benchmark

[English README](./README.md) · [试卷](./docs/exam-paper.zh-CN.md) · [判卷速查卡](./docs/judge-card.zh-CN.md) · [同族题组](./docs/item-bank.zh-CN.md) · [方法论](./docs/methodology.zh-CN.md) · [完全开源发行档](./docs/distribution.md) · [FAQ](./docs/faq.md)

> **GitHub 完全开源。** 本仓库所有文档一律公开：题面、参考答案、评分细则、W1–W6 全题组、判卷工具、方法论与术语表，全部可见。没有私有分支、没有隐藏题库、没有准入申请。结果之所以还能解释，靠的是**只贴试题 A** 与**记录输入档位**，而不是靠藏文件。

**版本** 1.1.0（完全开源发行档） · **许可** [CC BY 4.0](./LICENSE) · **定位** 公开规范与教学工具，不是排行榜

---

## 这是什么

`Pelican Wheelie` 是一道面向**图形程序合成**的单题开放式测评。模型只收到一句话——也就是 [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt) 的全部内容（[英文对照](./exam-a.en.txt)）：

> 创建一个单文件 HTML，用 SVG 绘制一段可循环的 2D 动画：一只鹈鹕骑着自行车飙车，仍然是一辆完整的自行车，但只有后轮着地，前轮腾空，且前轮上下摇摆。

这就是**试题 A**。仓库里其余一切（参考答案 B、13 条观察项、评分表、冻结帧流程）都是公开的判卷参考资料。

`A_only` 档测的是：**只给一个反事实约束，模型自发补全了多少自洽结构**。由于本仓库完全开源，我们**不宣称模型从没见过这道题**；口径见 [完全开源发行档](./docs/distribution.md)。

## 为什么值得做

| 版本 | 真正考什么 | 靠背答案能过吗 |
|---|---|---|
| 静态鹈鹕骑车 SVG | 记不记得零件长相 | 能，且早已饱和 |
| 鹈鹕**蹬车** | 一个耦合转动（`θ` 同时驱动脚、曲柄、辐条、链条） | 半能，一个变量锁死全片 |
| 鹈鹕**飙车** | 单点支撑、力矩、冲量传播、柔度分层、深度序 | 基本不能 |

原始梗（Simon Willison，2024）已被发布会、博客、demo 喂了两年。本卷不另起炉灶，而是**在原题上改一个约束**：扰动成本极低、模板很难蒙、失败还能定位。

## 目录

```
pelican-wheelie-benchmark/
├── README.md / README.zh-CN.md        本说明，英 / 中
├── exam-a.zh-CN.txt / exam-a.en.txt   ★ 只有试题 A，复制这一句，别的都别贴
├── LICENSE                            CC BY 4.0
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── distribution.md                完全开源发行档 + 三档记分（中英）
│   ├── exam-paper.zh-CN.md / .en.md   试题 A + 参考答案 B + 评分标准 + 效度边界
│   ├── judge-card.zh-CN.md / .en.md   一页 A4 速查卡（纯文本）
│   ├── judge-card.html                 可打印 A4 卡，带中英切换
│   ├── item-bank.zh-CN.md / .en.md    锚题 A + W1–W6 单轴扰动卷（公开）
│   ├── methodology.zh-CN.md / .en.md  测量原理、R 值、开源后的效度
│   ├── glossary.md                    中英术语对照（规范性）
│   └── faq.md                         中英 FAQ
├── rubric/
│   ├── rubric.yaml                    机器可读：13+1 条、权重、否决项、输入档位
│   ├── scoring-template.csv           空白评分记录表（含 input_track）
│   └── README.md                      字段说明
└── tools/
    └── freeze-frames.md               用 Playwright 批量抓 `?t=` 冻结帧
```

## 五分钟上手

1. 复制 [`exam-a.zh-CN.txt`](./exam-a.zh-CN.txt)（或 [`exam-a.en.txt`](./exam-a.en.txt)），**只把这一句**贴进一个干净会话；不要附任何其它文件。
2. 收且只收一个 `.html`；记录模型标识、版本、温度、可用工具链、耗时，以及已知的训练截止日期。
3. 抓 8 个冻结帧：[`tools/freeze-frames.md`](./tools/freeze-frames.md)。
4. 用 [`judge-card.html`](./docs/judge-card.html) 或 [`rubric.yaml`](./rubric/rubric.yaml) 打分。
5. 填 [`scoring-template.csv`](./rubric/scoring-template.csv)，`input_track` 写 `A_only`。

**硬规则**：单次生成、10 分钟上限、允许 1 次重试；禁止人工改码、禁止补 `xmlns`、禁止挑展示帧；只认冻结帧；美术风格一律不计分。

**如果你选择贴 B**（完全没问题，那测的是规格遵循与条件响应），把该场标为 `B_merged`，单独成表，**不要和 `A_only` 混在一张表里比分**。三档规则见 [`distribution.md`](./docs/distribution.md)。

## 语言口径

**中文试题 A 为权威原题**，英文 A 是供国际复现的对照翻译。一次施测只能用**一种**语言版本；横向比较的所有模型必须用**同一**语言版本，并在评分表记录。不得在一次比较里混用两版，也不得给 A 追加任何澄清。两版若出现歧义分歧，以中文为准，并提 issue。

术语统一遵循 [`docs/glossary.md`](./docs/glossary.md)。

## 故意不放进仓库的东西

**不提供任何参考实现**：没有答案 HTML、GIF、SVG 成品或绘图脚本。完全开源指的是公开**测量装置**，不是公开**答案**：一旦答案可复制，「只贴 A」这个动作就变成抄写入口，`A_only` 档当场归零。演讲需要 demo，请放在独立且不互链的仓库，并在该仓库 README 首行写明「含参考实现，不可用于 `A_only` 档记分」。详见 [`distribution.md`](./docs/distribution.md)。

## 完全开源后的边界

本仓库里每一道题都是**公开题**，可能已经进过训练语料。因此本版**不宣称抗饱和**。让结果仍然可解释的不是保密，而是三条诚实记录：

- `input_track`（`A_only` / `B_merged` / `trend`）——绝不跨档比较；
- `R = S_W / S_A`——每次都让锚题 A 与 W 卷同跑；
- `training_cutoff`——若 A 分集体上涨而 `R` 不动，按疑似语料污染处理，而非能力提升。

完整论证见 [`methodology.zh-CN.md`](./docs/methodology.zh-CN.md) 与 [`distribution.md`](./docs/distribution.md)。

## 边界

**窄而深**。只测 SVG/JS 程序合成中的物理直觉与工程自洽度，**不可**外推成通用智商排名，也不可外推到代码、数学、推理或 Agent 能力。不同试卷版本、不同输入档位之间的分数不可直接比较。

## 贡献

见 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。最欢迎：新的单轴扰动题、翻译、冻结相位边界用例、独立判卷一致性数据。

## 引用

见 [`CITATION.cff`](./CITATION.cff)。请注明版本——1.0.0 到 1.1.0 之间，评分细则与发行口径都变了。
