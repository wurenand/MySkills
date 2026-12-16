---
name: module-deep-dive
description: >-
  Break down and explain an existing codebase module progressively from macro architecture
  to configuration usage, concrete numerical step-by-step execution traces, debugger breakpoints,
  and self-check exercises, outputting a self-contained interactive HTML tutorial.
  Use when the user asks to understand, dissect, learn, or generate a learning tutorial/guide
  for a project module or system (e.g., combat/damage pipeline, buff/GAS, skill system, UI framework,
  networking/RPC, or any unfamiliar code module — "拆解模块", "讲解这个系统", "学习模块实现",
  "生成模块教程HTML").
---

# Module Deep-Dive Tutorial Generator

Turn a complex, unfamiliar codebase module into a **progressive, anti-overload interactive HTML tutorial** that builds real mental models instead of dumping walls of text or unreadable diagrams.

## Core Teaching Principles

1. **Peel the Onion (循序渐进)**: Never mix high-level pipeline stages with low-level formulas or dozens of struct fields on the same screen. Present one cognitive layer at a time.
2. **Ground Everything in Real Code**: Every file path, class name, function name, struct field, config property, and execution order MUST be read and verified directly from the project codebase. Never invent symbols or assume formulas.
3. **Subtract Noise (做减法)**: Highlight the 20% of classes/structs/fields that carry 80% of the logic. Explicitly omit trivial boilerplate or edge fields (mentioning they exist without listing every one).
4. **Concrete Over Abstract**: Whenever a module involves numerical calculations, state transitions, or data transformations, trace a **real concrete example with specific numbers** (e.g., `BaseDamage = 100 → Crit 150 → Block 105 → Final 55`) step by step.
5. **Active Over Passive**: Do not stop at passive reading. Always include concrete IDE debugger breakpoints (file + function + Watch variables) and realistic "what if" self-check quizzes so the learner actively verifies their understanding.

---

## Workflow

### Step 1: Scope & Target Identification

1. Identify the target module, feature, or entry point from the user's request.
2. If the user's target is too broad (e.g., "entire game client"), briefly propose 2–3 focused module slices (e.g., "伤害计算与同步流程", "技能释放与打断流程") or pick the clearest core flow and state the scope explicitly.
3. Determine where to save the HTML file:
   - Default to a clean, predictable path in the workspace (e.g., `docs/tutorials/<module-slug>-guide.html` or `./<module-slug>-guide.html` if no `docs/` exists), or the user's requested path.
   - Tell the user the exact saved path at the end.

### Step 2: Codebase Reconnaissance (Read Real Code First)

Explore the codebase systematically before writing anything. Collect verified facts for **5 layers**:

1. **Layer 1 — Macro Architecture & Pipeline Stages (宏观架构与流水线)**:
   - Module's single-sentence purpose and its boundary with upstream callers & downstream consumers (e.g., Input → Skill → **Damage Pipeline** → Attribute/Health + RPC → Client Hit Reaction).
   - Break the main runtime flow into **5 to 7 black-box stages** in strict execution order.
   - For each stage, record: stage name, primary `Class::Function` + file path, one-sentence responsibility, and **early-return / short-circuit conditions** (e.g., invincible, dodged, already dead).
   - Note authority/threading boundaries where relevant (e.g., Server vs. Client, GameThread vs. RenderThread, RPC boundary).

2. **Layer 2 — Core Data Structures (核心数据包减法)**:
   - Identify the **2 to 4 most important structs/classes** flowing through this module.
   - Group each struct's key fields (keep to the **top 5–8 most critical fields**) by lifecycle role:
     - **Immutable Input / Identity** (只读输入/身份)
     - **Mutable Process Context** (过程草稿/中间修改值)
     - **Final Settlement Result** (最终结算结果)
     - **Network / Sync Payload** (网络裁剪同步包，if applicable)
   - Record where each struct is created, mutated, and consumed.

3. **Layer 3 — Usage & Configuration Cookbook (具体用法与配置项)**:
   - Find the actual configuration assets, data tables, `UPROPERTY` / config fields, enums, GameplayTags, or registration hooks that designers/developers touch to use this module.
   - Build a clean reference table: `配置项 / 字段名` | `所在类/表` | `作用说明` | `常见取值 / 注意事项`.
   - Write **2 to 3 concrete, practical usage examples** (recipes) showing how to configure or extend the module for real requirements (e.g., "配置一个可暴击、附带减伤穿透的技能" or "如何接入一个新的 Buff 钩子").

4. **Layer 4 — Concrete Numerical / State Step-by-Step Trace (具体数值/状态单步推演)**:
   - Design **1 primary concrete scenario** (plus **1 short-circuit / edge scenario** if helpful, such as "闪避提前中断" or "技能被打断清理").
   - Assign explicit, realistic concrete values (e.g., `BaseDamage = 100`, `CritMultiplier = 1.5`, `BlockReduction = 30%`, `Shield = 50`).
   - Trace the exact execution step by step (6–10 steps) against the **real project code**:
     - Active stage & `Class::Function` (`relative/path/File.cpp:Line`)
     - Short focused code excerpt or exact formula from the project (5–15 lines max, with concise inline Chinese comments)
     - **Live Variable Diff**: exact `Before → After` values for the affected fields at this step, plus a plain-language explanation of *why* this step happens in this exact order.

5. **Layer 5 — Hands-On Mastery: Breakpoints & Self-Check Quiz (动手实操与自测)**:
   - **Debugger Breakpoint Route**: 4–6 exact breakpoints (`FilePath` + `FunctionName` + line/location hint) in execution order, plus the **2–3 Watch variables** to inspect at each stop.
   - **Common Pitfalls / Architecture Red Lines**: 3–4 traps specific to this module (e.g., cleanup on interrupt/death, order-of-operations bugs, Tick abuse, client/server desync).
   - **3 Practical Self-Check Questions** (with click-to-reveal answers):
     1. *Feature extension*: "If a designer asks for [new rule], which stage and struct field do you modify?"
     2. *Hook/Event placement*: "If you need to trigger [side effect], before/after which stage must it run and why?"
     3. *Bug triage*: "If [symptom] happens at runtime, how do you bisect which stage went wrong?"

### Step 3: Build the Self-Contained Interactive HTML Tutorial

Read [references/html-template-spec.md](./references/html-template-spec.md) before writing the HTML file, and strictly follow its design and interactivity specification:

- **Single self-contained HTML file** (inline CSS, inline Vanilla JS, inline SVG/HTML diagrams — **zero external CDN dependencies** so it opens reliably offline or on restricted corporate networks).
- **Progressive Tab / Chapter Layout** (never a single endless wall of text):
  1. `01 宏观架构` (Interactive clickable pipeline diagram + upstream/downstream context + early-return markers)
  2. `02 核心数据结构` (Categorized struct cards with lifecycle badges: Created / Mutated / Consumed)
  3. `03 配置与用法实例` (Config reference table + concrete recipe cards)
  4. `04 数值/流程单步推演` (Interactive Prev/Next/Play stepper with scenario switcher, highlighted pipeline progress, focused code snippet, and animated Before→After variable diff panel)
  5. `05 断点实操与自测` (Copyable breakpoint checklist + architecture red lines + interactive reveal-answer quiz cards)
- Write clean, readable Chinese prose tailored for a junior-to-mid developer; keep explanations crisp and concrete.

### Step 4: Verify & Present

1. Verify the generated HTML file:
   - Check that the file exists and has no broken tags, unclosed `<script>`/`<style>` blocks, or external CDN `<script src="http...">` / `<link href="http...">` dependencies.
   - Confirm that every referenced class/function/file path came from the codebase you inspected.
2. In your final response to the user:
   - Provide a clickable `file://` link to the generated HTML file and tell them they can double-click it to open directly in any browser.
   - Briefly summarize the 5–7 stages discovered (3–5 lines max — don't repeat the whole HTML).
   - Suggest the next hands-on action: e.g., open Tab 4 to step through the numbers once, then follow Tab 5's breakpoints in the IDE, and come back to discuss any part or answer the self-check questions together.
