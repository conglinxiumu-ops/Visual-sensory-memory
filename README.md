# ⚡ FLASH RECALL · Sperling 局部报告法

> 一个用于实验心理学课堂演示的感觉记忆（瞬时记忆）容量经典实验，单文件部署，开箱即用。

---

## 📖 关于本实验

**局部报告法（Partial Report Procedure）** 由 George Sperling 于 1960 年提出，是证明**感觉记忆**（Visual sensory memory/iconic memory，或称瞬时记忆）存在及其容量限制的里程碑式实验。被试注视屏幕上短暂闪现的 3×4 字母矩阵（仅 50 ms），然后在听到提示音后报告提示音所指示的那一行字母。

Sperling 的核心发现在于：当提示音**立即**响起时，被试几乎可以正确报告被提示行的全部 4 个字母（正确率 ~75%，由此推断感觉记忆容量约为 12×75% = 9 个字母）；但当提示延迟到 300–500 ms 后，正确率急剧下跌至接近**整体报告**水平（约 4.5 个字母/12，即 ~37.5%）。这说明视觉感觉记忆的容量非常大，但信息在几百毫秒内迅速衰减。

本程序以 **"极简学术 · Minimal Academic"** 设计语言构建——纯白背景、极简 letter-spacing、蓝色单强调色——将被试注意力完全集中在字母刺激与提示音上，最大化实验信度。

---

## 🎮 实验设计

### 流程

```
欢迎页（输入被试编号及人口学信息）
    ↓
说明页（三步卡片 + 音调图示）
    ↓
练习阶段（10 试次，字母呈现 120 ms，帮助被试适应任务节奏）
    ↓
Block 1 · 局部报告上半（50 试次，字母呈现 50 ms）
    ↓
中场休息 → Block 2 · 局部报告下半（50 试次）
    ↓
Block 3 · 整体报告（20 试次，无提示音，报告全部 12 个字母）
    ↓
结果页（延迟条件正确率条形图 + 整体报告基线 + 分条件明细表 + CSV 导出）
```

### 条件设计

| 条件 | 说明 | 提示延迟 | 每条件试次 |
|:---:|---|---|:---:|
| **局部报告** | 提示音指示报告某一行（上/中/下） | 0 ms | 20 |
| **局部报告** | 同上 | 150 ms | 20 |
| **局部报告** | 同上 | 300 ms | 20 |
| **局部报告** | 同上 | 500 ms | 20 |
| **局部报告** | 同上 | 1000 ms | 20 |
| **整体报告** | 无提示音，报告全部 12 个字母（基线） | — | 20 |

> 总计 **130 试次**（10 练习 + 100 局部 + 20 整体），预计用时 15–20 分钟。

### 刺激参数

| 参数 | 取值 |
|---|---|
| 矩阵大小 | 3 行 × 4 列（12 个位置） |
| 字母池 | 21 个辅音字母（B C D F G H J K L M N P Q R S T V W X Y Z，无元音以防组词） |
| 刺激呈现时间 | **50 ms**（正式实验）/ **120 ms**（练习阶段） |
| 注视点呈现 | 500 ms（各试次开始前） |
| 提示延迟 | 0 / 150 / 300 / 500 / 1000 ms（从刺激消失起算） |
| 提示音 | 高音 880 Hz（上行）/ 中音 440 Hz（中行）/ 低音 220 Hz（下行），持续 200 ms |
| 提示行平衡 | 上/中/下三行在每个延迟条件内等比出现 |
| 反应方式 | 键盘输入单个字母，自动跳格；按 Backspace 回退修改 |
| 反馈时长 | 1500 ms（显示正确/错误标记 + 声音反馈） |
| 试次间隔（ITI） | 800 ms |

### 核心因变量（DV）

| 指标 | 公式 / 说明 |
|---|---|
| **局部报告正确率曲线** | 各延迟（0/150/300/500/1000 ms）下被提示行字母的平均正确数 / 4 |
| **整体报告正确率** | 全部 12 个位置的平均正确数 / 12（基线，经典结果 ~37.5%） |
| **感觉记忆半衰期** | 正确率从 0ms 降至 (峰值 − 基线)/2 + 基线 时所对应的延迟 |
| 反应时 | 从刺激出现到提交答案的时间（各条件分开计算） |

**预期模式**：

- 0 ms 延迟正确率最高（~75%），随延迟增加单调下降
- ~300 ms 后正确率趋近整体报告水平
- 整体报告正确数约 4–5 个字母（12 个中），即 ~33–42%

---

## ✨ 功能特性

- **零依赖**：单个 `index.html` 文件，无外部资源（仅 Google Fonts CDN 可选）、无网络请求，双击即可运行
- **被试人口学信息**：欢迎页可填写编号（必填）、年龄、性别、受教育程度，写入 CSV 导出
- **5 延迟 + 整体报告**：6 种实验条件，各 20 试次，试次顺序在各阶段内完全随机（Fisher-Yates 洗牌）
- **听觉提示音**：Web Audio API 实时合成三种音高（高/中/低），声音参数集中在 CONFIG 对象
- **3×4 应答网格**：局部报告时提示行蓝色高亮、其余行灰色弱化；整体报告时全部 12 格启用
- **逐格反馈**：提交后每格以绿框（正确）/ 红框（错误）/ 浅红（漏填）标记，同时显示正确数
- **即时音效**：正确 ≥ 75% → 双音上行和声；< 25% → 三角波下行；Web Audio API 合成，按 `M` 静音
- **自动跳格输入**：输入一个字母后自动聚焦下一格，Backspace 回退到前一格，箭头键左右移动
- **练习阶段**：10 个试次，字母呈现时间更长（120 ms），结果不计入正式统计
- **中场休息**：局部报告 100 试次中间自动弹出休息页，显示当前正确率
- **结果可视化**：5 个延迟条件 + 整体报告的彩色条形图，一目了然的衰减曲线
- **明细表**：分条件的试次数、平均正确数、正确率、平均反应时
- **CSV 导出**：一键导出完整数据（UTF-8 含 BOM），含主试次表、人口学信息、分条件汇总、元数据
- **响应式布局**：960px / 640px 双断点；手机上 HUD 折叠为 2×2、刺激网格自适应缩小

---

## 📊 数据格式

点击结果页的 **"Export Data · 导出 CSV"** 按钮，将下载一个 UTF-8（含 BOM）的 CSV 文件，文件名格式：

```
SperlingPartialReport_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

CSV 包含 **3 个区段**：

### 1️⃣ 主试次表

| 字段 | 说明 |
|:-----|:-----|
| `participant_id` | 被试编号 |
| `trial` | 试次序号（1-based，全局） |
| `block` | 区组标签（P=练习, 1=局部报告上半, 2=局部报告下半, W=整体报告） |
| `is_practice` | 是否练习试次（0/1） |
| `condition` | `partial` 或 `whole` |
| `delay_ms` | 提示延迟（整体报告为 0） |
| `cued_row` | 被提示行（0=上, 1=中, 2=下；整体报告为空） |
| `stimulus` | 12 个刺激字母（按行拼接，无分隔符） |
| `target_row` | 目标行 4 个字母（整体报告则为全部 12 个） |
| `response` | 被试输入的字母（按行拼接） |
| `correct_count` | 正确字母数 |
| `total_positions` | 总应答位置数（局部 4 / 整体 12） |
| `accuracy` | 正确率（correct_count / total_positions） |
| `rt_ms` | 反应时（ms，从刺激出现到提交） |
| `rt_ms_since_start` | 距实验开始的累计毫秒数 |
| `trial_duration_ms` | 本试次总耗时（从试次开始到提交） |
| `iso_timestamp` | 试次开始的 ISO 时间戳 |

### 2️⃣ 人口学信息

`age`（年龄）、`gender`（性别）、`education`（受教育程度）。

### 3️⃣ 分条件汇总 + 元数据

每个延迟条件下的试次数、平均正确数、平均正确率、平均反应时；整体报告对应行；实验起止时间戳、被试 ID。

---

## 📁 文件结构

```
.
├── README.md      # 本文件
└── index.html     # 全部代码：HTML + CSS + JavaScript，约 1,700 行
```

---

## 🚀 快速开始

### 方式 1：本地直接打开

下载 `index.html`，双击在浏览器中运行。

### 方式 2：本地服务器（推荐，音效权限更稳定）

```bash
python3 -m http.server 8000
# 或
npx serve
```

然后访问 `http://localhost:8000/index.html`。

### 方式 3：免费在线部署

直接上传到 [Vercel](https://vercel.com) / [Netlify](https://netlify.com) / GitHub Pages 即可。

---

## 🛠️ 自定义与二次开发

所有可调参数集中在 `<script>` 顶部的 `CONFIG` 对象。用任意文本编辑器打开 `index.html`：

### 修改提示延迟或试次数量

定位到 `CONFIG` 对象：

```javascript
const CONFIG = {
  CUE_DELAYS: [0, 150, 300, 500, 1000],  // 延迟条件列表（ms），可增删
  TRIALS_PER_DELAY: 20,     // 每延迟试次数
  WHOLE_REPORT_TRIALS: 20,  // 整体报告试次数
  PRACTICE_TRIALS: 10,      // 练习试次数
  STIMULUS_DURATION_MS: 50, // 正式实验刺激呈现时间
  PRACTICE_STIMULUS_MS: 120,// 练习阶段刺激呈现时间
};
```

### 修改提示音音高

```javascript
HIGH_TONE_FREQ: 880,  // 高音 = 上行（Hz）
MED_TONE_FREQ:  440,  // 中音 = 中行（Hz）
LOW_TONE_FREQ:  220,  // 低音 = 下行（Hz）
```

### 修改字母池

```javascript
CONSONANTS: 'BCDFGHJKLMNPQRSTVWXYZ'.split(''),
```

替换为任意不包含元音的辅音集合。如需包含数字或符号，同步调整 `maxlength` 和输入过滤逻辑。

### 修改矩阵大小

```javascript
MATRIX_ROWS: 3,
MATRIX_COLS: 4,
```

> ⚠️ 改矩阵大小后需同步修改 CSS 中的 `.stimulus-grid` / `.response-grid` 的 `grid-template`，以及提示行平衡逻辑。

### 修改视觉主题

定位到 `:root` CSS 变量（约第 14 行）：

```css
:root {
  --bg:        #FAFAF7;   /* 整体背景 */
  --paper:     #FFFFFF;   /* 卡片背景 */
  --ink:       #0A0A0A;   /* 主文字色 */
  --accent:    #2563EB;   /* 强调色（提示行高亮、进度条） */
  --success:   #16A34A;   /* 正确反馈色 */
  --error:     #DC2626;   /* 错误反馈色 */
}
```

### 去掉 Block 分隔

如需连续完成全部 130 试次（不休息），在 `advanceTrial()` 函数中将 block break 逻辑对应的条件判断注释掉。

### 仅做局部报告

将 `CONFIG.WHOLE_REPORT_TRIALS` 设为 `0` 即可，整体报告 block 会自动跳过。

---

## 🖥️ 浏览器兼容性

支持所有现代浏览器（Chrome / Firefox / Safari / Edge 最近 2 年版本）。不支持 IE。

推荐分辨率：≥ 1024×768（字母网格需要足够空间）。640px 以下自动适配手机布局——HUD 折叠 2×2、字母网格缩小至 56px 每格、键盘提示隐藏。

> 💡 **音效说明**：Web Audio API 要求用户首次交互后才能播放声音（浏览器政策）。首次点击或按键后，提示音和反馈音效均正常工作。若完全无声音，请确认未按 `M` 键关闭音效，以及浏览器未屏蔽网页音频。

---

## 📚 参考文献

Sperling, G. (1960). The information available in brief visual presentations. *Psychological Monographs: General and Applied, 74*(11), 1–29. <https://doi.org/10.1037/h0093759>

Averbach, E., & Coriell, A. S. (1961). Short-term memory in vision. *Bell System Technical Journal, 40*(1), 309–328.

Neisser, U. (1967). *Cognitive psychology*. Appleton-Century-Crofts.

Coltheart, M. (1980). Iconic memory and visible persistence. *Perception & Psychophysics, 27*(3), 183–228. <https://doi.org/10.3758/BF03204258>

---

## 🤝 Skill与其他实验项目

本项目的设计与文档结构运用到 [psychology-experiment-builder](https://github.com/conglinxiumu-ops/psychology-experiment-builder) Skill 。其他心理学实验项目陆续更新中，可在 [conglinxiumu-ops](https://github.com/conglinxiumu-ops/) Github仓库中查询下载。

---

## 📄 许可证

本项目采用 **MIT License** 开源，您可以自由地使用、修改和分发，无论是用于教学演示还是学术研究。

---

<div align="center">

**⚡ FLASH RECALL**

*Made for the curious minds of Experimental Psychology.*

</div>
