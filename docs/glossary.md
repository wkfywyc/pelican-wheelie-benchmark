# Glossary / 中英术语对照（规范性）

**Pelican Wheelie Benchmark v1.1.0**

> 本表是两份翻译的**规范性依据**。新增文档、题组、判卷卡或 issue 中的术语必须与本表一致，不得自造同义词。中文试题 A 为权威原题；英文 A 只是对照翻译，术语冲突时以中文概念为准。
>
> This table is **normative** for both translations. All new documents, items, judge cards and issues must use these terms; do not invent synonyms. The Chinese Exam A is authoritative; the English A is a reference translation and, where concepts conflict, the Chinese reading governs.

| # | 中文 | English | 定义 / Definition |
|---|---|---|---|
| 1 | 试题 A | Exam A | 发给被测模型的唯一文本 / the only text sent to the model |
| 2 | 参考答案 B | Reference answer B | 判卷人用的 13 条规格，不发送 / 13-item judge-side specification, never sent |
| 3 | A/B 隔离（历史术语） | A/B isolation (legacy) | v1.0.0 含义：A 与 B 文件隔离；v1.1.0 已收窄为术语 36「输入隔离」/ v1.0.0: file-level separation; in v1.1.0 narrowed to term 36, input isolation |
| 4 | 自发补全观察项 | spontaneous-behaviour observation item | 模型未被要求却自己补出的结构 / structure the model adds without being told |
| 5 | 反事实约束 | counterfactual constraint | 显式违反常识的条件（仅后轮着地）/ a condition that explicitly violates a prior |
| 6 | 单点支撑 | single support point | 唯一接地点 / exactly one contact point |
| 7 | 绕轴俯仰 | pitch about the axle | 车架绕后轴旋转，非平移 / rotation of the frame about the rear axle, not translation |
| 8 | 悬挂颤动 | suspension tremor | 叠在俯仰上的小幅竖直颤动 / small vertical tremor layered on the pitch |
| 9 | 冻结帧 | frozen frame | `?t=` 定格的单帧 / a single frame frozen via `?t=` |
| 10 | 相位交叉点 | phase crossing | 不同频率的极值相遇处，错误高发 / instants where extrema of different frequencies meet; where errors hide |
| 11 | 同源不同步 | common-source, dephased | 同一冲量驱动、按不同延迟传播 / one impulse source, propagated with different delays |
| 12 | 去相位 / 不同频 | dephasing | 摇摆与踏频频率不成整数比 / swing and cadence at non-integer-related frequencies |
| 13 | 接触冲量 | contact impulse | 座垫传给身体的力 / force delivered by the saddle into the body |
| 14 | 接触凹口 | contact dimple | 座垫压出的局部凹陷 / local indentation at the saddle contact |
| 15 | 表面锚定 | surface anchoring | 腿根取身体轮廓上的点，而非固定坐标 / leg root placed on a contour point, not a fixed coordinate |
| 16 | 两骨逆运动学 | two-bone IK | 由髋与脚求膝的逐帧解算 / per-frame solve for the knee from hip and foot |
| 17 | 深度序 / 图层序 | depth order / layer order | 近腿 > 车架 > 远腿的遮挡关系 / occlusion: near leg > frame > far leg |
| 18 | 柔度 | compliance | 单位冲量下的形变量；越大越软 / deformation per unit impulse; higher = softer |
| 19 | 近似刚体 | quasi-rigid body | 刚度很高但形变非零的部件 / very stiff yet with non-zero deformation |
| 20 | 纯刚体（禁止） | rigid body (forbidden) | 零形变硬编码部件 / a part hard-coded to zero deformation |
| 21 | 气动弹性 | aeroelastic flexibility | 羽片末端受空气阻力产生的形变 / feather-tip deformation under aerodynamic drag |
| 22 | 迎风角速度 | apparent-wind angular velocity | 气动项的独立力源 / the independent driver of the aero term |
| 23 | 姿态补偿 | pose compensation | 前倾、缩脖、头部反向旋转稳视线 / forward pitch, neck shortening, head counter-rotation |
| 24 | 状态方程级生成 | state-equation-level generation | 按时间求解状态而非摆关键帧 / solving state over time rather than posing keyframes |
| 25 | 扰动保持率 | perturbation retention | `R = S_W / S_A` / `R = S_W / S_A` |
| 26 | 锚题 | anchor item | 每次必测的 A / A, run every round |
| 27 | 单轴扰动 | single-axis perturbation | 每题只改一个约束 / changing exactly one constraint per item |
| 28 | 一票否决 | veto | 命中即记 0 的条件 / condition that forces a 0 |
| 29 | 污染监测 | contamination monitoring | A 分涨而 R 平时的疑似泄漏检测 / detecting leakage when A rises but R stays flat |
| 30 | 侧面推断 | side inference | 仅限窄域的能力信号，非通用排名 / narrow-domain signal only, not a general ranking |

## 易错对 / Common confusions

| 不要写 / Avoid | 应写 / Use | 原因 / Why |
|---|---|---|
| softness / 软度 | compliance / 柔度 | 柔度是力学位移量，软度无定义 / compliance is a mechanical quantity |
| 刚性部件 / rigid part | 近似刚体 / quasi-rigid body | 本卷禁止零形变部件 / zero-deformation parts are forbidden |
| 缩放 / scaling | 接触点锚定压扁 / anchored compression | 全鸟缩放即 V3 / uniform scaling triggers V3 |
| 上下浮动 / bobbing | 绕轴俯仰 / pitch about the axle | 平移与旋转是第 4 条的判据 / item 4 distinguishes them |
| 延迟 = 随机 / delay = random | 延迟 = 同源冲量的传播时差 / delay = propagation lag of one impulse | 延迟必须可复现、成周期 / must be deterministic and periodic |
| 空气阻力 = 接触力 / drag = contact force | 独立力源 / independent force source | 两股力必须错拍 / the two must be out of phase |

## v1.1.0 新增术语 / Added in v1.1.0

| # | 中文 | English | 定义 / Definition |
|---|---|---|---|
| 31 | 完全开源发行档 | fully-open distribution | 题面、B、题组、rubric、工具全部公开，无私有 fork / all documents public, no private fork |
| 32 | 输入档位 | input track | `A_only` / `B_merged` / `trend`，评分表必填 / mandatory score-sheet field |
| 33 | 只贴 A 档 | `A_only` track | 本次输入只有题面 A，且会话干净 / only A pasted, clean session |
| 34 | 并入 B 档 | `B_merged` track | 输入或上下文含 B / 判卷资料 / 追问 / 上一轮候选 / B or judge material or a prior candidate in context |
| 35 | 趋势档 | `trend` track | 跨轮只报 R 与 H 中位数，不报绝对能力结论 / cross-round trends only, no absolute claims |
| 36 | 输入隔离 | input isolation | 本次输入与会话上下文的隔离；**不是**文件保密 / isolation of this run's input, not secrecy of files |
| 37 | 疑似语料污染 | suspected corpus contamination | `S_A` 集体上涨而 `R` 不动 / `S_A` rises across models while `R` stays flat |
| 38 | 测量装置 / 答案 | apparatus / answer key | 公开装置，不公开答案实现 / publish the apparatus, withhold the solution artifact |

> 术语 3「A/B 隔离」在 v1.1.0 中的含义已收窄为术语 36「输入隔离」；历史文档中保留的 A/B 隔离字样按输入隔离理解。
> Term 3 ("A/B isolation") is narrowed in v1.1.0 to term 36 ("input isolation"); older wording should be read accordingly.

