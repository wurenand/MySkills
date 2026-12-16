# Interactive HTML Tutorial Specification

Follow this specification when generating the single-file HTML tutorial for `module-deep-dive`.
The goal is an **anti-overload, interactive learning tool** that a developer actually wants to click through and study—never a static wall of text or an unreadable giant box-and-arrow graph.

---

## 1. Hard Technical Constraints

- **100% Self-Contained Single File**: All CSS inside `<style>`, all JS inside `<script>`, all icons/diagrams as clean HTML/CSS components or simple inline `<svg>`.
- **Zero External Network Dependencies**: Do NOT use CDN links (`mermaid`, `tailwindcss`, `highlight.js`, Google Fonts, FontAwesome, etc.). The file must render identically when double-clicked offline on any machine.
- **No Fragile Text-in-SVG Overlaps**: Prefer structured HTML/CSS Flexbox/Grid pipeline nodes connected with crisp inline SVG arrows (`→` / `↓`) over raw hand-positioned SVG boxes where Chinese text can overflow or clip.
- **Responsive & Readable**: Max content width `1120px`, generous whitespace, comfortable line height (`1.65`), system font stack:
  `-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`
  and monospace stack:
  `"JetBrains Mono", "Cascadia Code", Consolas, Menlo, monospace`.

---

## 2. Visual Aesthetic & Palette

Use a calm, high-contrast **technical documentation palette** (light surface for low reading fatigue, dark slate for code blocks):

- Page background: `#f6f8fb`
- Card surface: `#ffffff` with subtle border `1px solid #e2e8f0` and soft shadow `0 1px 3px rgba(15, 23, 42, 0.06)`
- Primary text: `#0f172a`, Secondary text: `#475569`, Muted text: `#64748b`
- Primary accent: `#2563eb` (active tab, active pipeline node, buttons)
- Semantic role badges:
  - Input / Identity (`只读输入`): `#0284c7` on `#e0f2fe`
  - Process Context (`过程变量`): `#d97706` on `#fef3c7`
  - Settlement / Result (`最终结果`): `#059669` on `#d1fae5`
  - Network / RPC (`网络同步`): `#7c3aed` on `#ede9fe`
  - Short-Circuit / Warning (`提前退出/红线`): `#dc2626` on `#fee2e2`
- Code block surface: `#0f172a`, text `#e2e8f0`, highlighted line background `rgba(56, 189, 248, 0.16)` with left border `3px solid #38bdf8`.

---

## 3. Page Shell & Progressive 5-Tab Structure

Use a sticky header with:
1. Module title + one-sentence summary + scope badge (e.g., `UE C++ · 战斗系统`).
2. **5 numbered chapter tabs** (only one chapter visible at a time so the learner focuses on one layer without scrolling fatigue), plus a subtle "下一章 →" button at the bottom of each tab:
   - `01 宏观架构`
   - `02 核心数据结构`
   - `03 配置与用法`
   - `04 数值单步推演`
   - `05 断点与自测`

---

## 4. Component Blueprint by Tab

### Tab 1: `01 宏观架构` (Macro View & Interactive Pipeline)

1. **System Context Strip (3-column strip)**:
   - Left card: **上游调用方** (who triggers this module)
   - Center highlighted card: **当前模块定位** (1–2 sentence core responsibility)
   - Right card: **下游消费者** (who reacts to this module's output, e.g., HP/Attribute, UI, VFX/Montage)
2. **Interactive Clickable Pipeline (5–7 Stage Nodes)**:
   - Horizontal scrollable/wrapping row of numbered stage cards connected by arrows.
   - Each node displays ONLY: Stage Number, Stage Name, Authority Tag (`Server` / `Client` / `Shared` if applicable), and a tiny badge if it has an early-return exit (`⚡可提前终止`).
   - **Click any stage node** → updates a **Stage Inspector Panel** directly below showing:
     - Core entry function & file path (`ClassName::FuncName`, `Source/.../File.cpp`)
     - Plain-language responsibility (2–3 sentences max)
     - Input & Output summary
     - Early-return / short-circuit conditions (highlighted in red/amber badge if present)
   - Default to Stage 1 selected on page load so the inspector is never empty.

### Tab 2: `02 核心数据结构` (Struct Noise-Reduction View)

1. **Role Filter Pills** (`全部` / `只读输入` / `过程变量` / `最终结果` / `网络同步`).
2. **Struct Cards** (2–4 core structs only):
   - Card header: Struct name (`FMyDamageContext`), file path, and semantic role badge.
   - **Lifecycle Bar**: 3 mini pills: `创建于: [Stage/Func]` → `主要改写: [Stages]` → `最终消费: [Stages]`.
   - **Key Fields Table** (strictly top 5–8 most important fields):
     - Columns: `字段名` | `类型` | `归类` | `作用与变化时机`
   - Small footer note summarizing what edge fields were intentionally omitted to keep focus.

### Tab 3: `03 配置与用法` (Config Reference & Practical Recipes)

1. **Configuration Reference Table**:
   - Include a lightweight `<input>` filter box to search config field names or descriptions instantly.
   - Columns: `配置项 / 字段` | `载体 (DataAsset/表/类)` | `干什么用` | `典型取值 / 坑点`.
2. **Concrete Usage Recipes (2–3 Cards)**:
   - Each card models a real designer/developer task:
     - **需求场景** (e.g., "配一个暴击倍率 200%、且无视闪避的重击技能")
     - **配置 / 代码接入步骤** (concrete bullet list or minimal config snippet)
     - **底层走哪条路** (1–2 sentences linking back to Tab 1's stages)

### Tab 4: `04 数值单步推演` (Interactive Step-by-Step Tracer — Core Highlight)

This is the centerpiece that prevents passive skimming. Store trace steps cleanly in a JS array (`const SCENARIOS = [...]`).

1. **Scenario Switcher** (if 2+ scenarios exist, e.g., `场景 A：常规暴击 + 格挡结算` vs `场景 B：闪避提前中断`):
   - Switching scenario resets to Step 1 and displays a concise **Initial Setup Banner** showing the concrete starting numbers (e.g., `攻击者基础伤害 = 100 | 暴击倍率 = 1.5 | 受击者格挡减伤 = 30% | 护盾 = 50 | 当前血量 = 500`).
2. **Stepper Control Bar**:
   - Clickable step indicator dots/pills (`1` `2` `3` ... `N`)
   - `← 上一步` / `下一步 →` / `重置` buttons
   - Support Left/Right keyboard arrows when Tab 4 is active.
3. **Split Workspace (2 columns on desktop, stacked on narrow screens)**:
   - **Left Column — Execution Context**:
     - Current Step Title + Stage Badge + `Class::Function` + `FilePath:Line`
     - **Why this happens here**: 2–3 crisp sentences explaining what this step computes and why order matters.
     - **Focused Code Excerpt**: 5–15 real lines from the codebase (or exact verified formula), with the active calculation line visually highlighted.
   - **Right Column — Live Data State & Diff Panel**:
     - Lists the tracked variables of the active structs.
     - Variables **unchanged** at this step appear calm/muted.
     - Variables **modified** at this step get a crisp highlighted border and an explicit diff pill:
       `100  →  150` with a short reason tag (e.g., `× 1.5 暴击`).
     - If the current step is an **RPC / Network Sync** step, visually separate the "服务端完整上下文" from the "打包发送给客户端的精简 RPC 字段" so the learner sees exactly what crosses the network.

### Tab 5: `05 断点与自测` (Hands-On Debugger Route & Active Recall)

1. **Interactive PIE / IDE Breakpoint Checklist**:
   - Numbered checklist of 4–6 exact breakpoints in execution order.
   - Each row has:
     - Interactive checkbox (marks step done with strikethrough/green tint)
     - `FilePath` + `FunctionName` (with a one-click `复制` button to copy the function/symbol name for fast IDE search)
     - **重点观察的 Watch 变量** (2–3 concrete variables)
     - **验证目标** (what you expect to see when it hits)
2. **Architecture Red Lines / Common Pitfalls**:
   - 3–4 concise warning cards specific to this module (e.g., interrupt cleanup, order dependency, client prediction vs. server authority).
3. **Self-Check Quiz Cards (3 Questions)**:
   - Question prompt clearly stated (feature addition / hook timing / bug triage).
   - A `查看参考思路` toggle button that smoothly reveals/hides the answer (hidden by default so the learner actually thinks first!).

---

## 5. Quality Checklist Before Finishing

Before telling the user the HTML is ready, verify:
- [ ] Zero external `http://` or `https://` script/stylesheet/font links.
- [ ] Every JS event handler (`onclick`, `addEventListener`) references valid element IDs and data keys with no syntax errors.
- [ ] Tab 1 stage inspector works on click, Tab 4 stepper advances/rewinds cleanly and updates variable diffs accurately, Tab 5 quiz answers toggle cleanly.
- [ ] All code symbols, struct names, file paths, and calculation orders match the real project code (zero fabricated placeholders).
- [ ] Concrete numerical math in Tab 4 is arithmetically consistent from Step 1 to the final step!
