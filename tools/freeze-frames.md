# Freezing frames for judging / 批量抓取冻结帧（判卷工具）

**判卷侧工具，不是答案实现；本文件不含任何绘制代码。** / Judge-side tooling only — **no drawing code here**.

> **v1.1.0 完全开源**：本文件公开，读它不会「泄漏」什么；但 `A_only` 档要求本次只输入 `exam-a.*.txt` 那一句。若把本文件一起贴进上下文，请标 `B_merged`。/ Fully open in v1.1.0: reading this file leaks nothing, but the `A_only` track pastes only `exam-a.*.txt`; if this file is in context, label `B_merged`.

试卷规定「只认 `?t=` 冻结帧，不认演示截图」。本文件给出可复现的抓帧方法，保证「错只出现在相位交叉点」那两帧一定被抓到。
The exam accepts frozen `?t=` frames only. This file gives a reproducible capture method so the phase-crossing frames where errors hide are always captured.

---

## 1 默认 8 帧 / Default 8 phases

| t | 文件名建议 | 重点 / Focus |
|---|---|---|
| `0` | `t_000.png` | 循环衔接 / loop seam (item 1) |
| `0.0833` | `t_083.png` | 头补偿、尾滞后 / head comp., tail lag (13·10) |
| `0.1667` | `t_167.png` | 离地最大、压扁最深 / max clearance, deepest squash (4·9) |
| `0.25` | `t_250.png` | **★ 错拍 / off-beat extrema (10·12)** |
| `0.3333` | `t_333.png` | 脚在板、辐条链条 / feet, spokes, chain (3·6) |
| `0.5` | `t_500.png` | 深度序 / depth order (8) |
| `0.6667` | `t_667.png` | **★ 腿相位 / leg phase ≠ first peak (5)** |
| `0.8333` | `t_833.png` | 气动后掠、无触地 / aero sweep, no touchdown (12·4) |

---

## 2 Playwright 抓帧脚本 / Capture script

`capture.mjs`（判卷机本地保存，**不要提交进仓库**，见 `.gitignore` 的 `shots/`）：

```js
import { chromium } from 'playwright';
import { pathToFileURL } from 'node:url';
import fs from 'node:fs';

const file = process.argv[2];              // candidate.html
const base = pathToFileURL(file).href;
const phases = [0, 0.0833, 0.1667, 0.25, 0.3333, 0.5, 0.6667, 0.8333];
const names = ['000','083','167','250','333','500','667','833'];

fs.mkdirSync('shots', { recursive: true });
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 1280, height: 800 }, deviceScaleFactor: 2 });

for (let i = 0; i < phases.length; i++) {
  await page.goto(`${base}?t=${phases[i]}`, { waitUntil: 'load' });
  await page.waitForTimeout(250);          // 让脚本完成首帧渲染 / let JS paint
  await page.screenshot({ path: `shots/t_${names[i]}.png` });
}
await browser.close();
```

运行 / Run:

```bash
npm i -D playwright && npx playwright install chromium
node capture.mjs /absolute/path/to/candidate.html
```

**中**：`file://` 下 `?t=` 仍会作为 search 参数传给页面；若候选实现用 `location.search` 之外的写法读参数，按实现调整 URL，但**不得改候选文件本身**。
**EN**: Under `file://` the `?t=` query still reaches the page. If a candidate reads parameters differently, adjust the URL — **never edit the candidate file**.

---

## 3 变体 / Variants

| 卷 | 改动 / Change |
|---|---|
| W2 | `phases` 改为 12 个：`Array.from({length:12},(_,i)=>i/12)`，重点看 `0.1 / 0.3 / 0.7 / 0.9` / use 12 phases, focus on `0.1/0.3/0.7/0.9` |
| W6 | 额外抓点地前一帧、点地帧、弹起后一帧；先用肉眼定位事件时刻再补三个 t 值 / add pre-tap, tap and post-bounce frames after locating the event time |
| 循环衔接检查 | 再抓 `t=0.9999` 与 `t=0` 做像素差 / also capture `t=0.9999` vs `t=0` and diff |
| 放大复核 | 对 `t_250` / `t_667` 用 `page.screenshot({ clip: ... })` 裁髋部与踏板交叠处 / crop hip and pedal overlaps for zoomed review |

---

## 4 判卷注意 / Judge notes

- **只抓候选自己的渲染结果**，不要替它加 `xmlns`、改图层、调 CSS 或替换帧。/ Capture the candidate's own output only; never patch it.
- 若 `?t=` 无效或冻结后画面不自洽 → V4；若实现根本不支持参数化时刻 → 第 1 条不命中。/ Broken `?t=` → V4; no time parameterisation → item 1 missed.
- 冻结帧与演示截图不一致时，**以冻结帧为准**。/ Frozen frames override any showcase screenshot.
- 美术风格、配色、场景丰富度一律不计分。/ Art style is never scored.
- 建议双判卷各自独立抓一遍并比对，报 Cohen's κ；κ<0.6 先修速查卡措辞。/ Two judges should capture independently and report Cohen's κ; below 0.6, fix the judge-card wording first.

---

## 5 可选：源码静态检查 / Optional static checks

以下条目可辅助（**不替代**人工冻结帧）：/ These may assist but **do not replace** human frame review:

- 第 1、11 条：搜参数表与柔度常量，确认全部非零；/ items 1, 11: check parameter table and that all compliance constants are non-zero;
- 第 5 条：确认摇摆频率与踏频不是同一变量；/ item 5: verify swing and cadence are not the same variable;
- 第 12 条：确认气动项不复用接触冲量变量；/ item 12: verify aero does not reuse the contact-impulse variable;
- 第 8 条：确认 SVG 绘制顺序符合深度序。/ item 8: verify SVG paint order matches the depth stack.

第 9、10、13 条**必须人工放大冻结帧**判断。/ Items 9, 10 and 13 **require human zoomed judgement**.
