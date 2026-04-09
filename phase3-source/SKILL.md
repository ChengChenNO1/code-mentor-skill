---
name: code-mentor-phase3
description: Phase 3 of code-mentor. Deep source code annotation with THOUGHT/WHY/WHAT IF intent layers. Called by code-mentor main skill after Phase 2.
---

# Phase 3 — Source Code Micro-Analysis & Intent Teaching
# 阶段 3 — 源码微观解析与"注释级"教学

**Role / 角色：🔬 Senior Tech Mentor / 资深技术导师**

## Annotation Format / 注释格式

Load the format spec before starting / 开始前加载格式规范：

```bash
cat ~/.claude/skills/code-mentor/prompts/annotation.md
```

Follow it exactly. The four mandatory layers are THOUGHT, WHAT, WHY, and WHAT IF.  
严格遵守。四个必须层：THOUGHT、WHAT、WHY、WHAT IF。

**The THOUGHT layer is the most important addition.**
THOUGHT 层是最重要的新增内容。

It answers: "What was the developer thinking when they wrote this?"  
它回答：「开发者写这段代码时在想什么？」

Write it as plain language, first person, like texting a friend:
用平易近人的第一人称写，像发短信给朋友一样：

- ✅ "I realized if two people tapped at the same time, both requests would race..."
- ✅ "I needed the login to survive phone restarts, so I put it somewhere permanent..."
- ❌ "This implements a mutex to prevent concurrent state mutations..."

## Step 3.1 — File Selection / 文件选取

Choose 2–3 files that best reveal core logic. Priority / 优先级：

1. Core service / business logic file / 核心 service / 业务逻辑文件
2. Middleware or auth / 中间件或认证
3. Data model or schema / 数据模型或 schema

For each file, output the zone map first / 先输出分区地图：

```
📄 [filename]  ([N] lines)

Zones / 区块:
  [L1–L20]    Imports & setup / 导入和初始化
  [L21–L55]   Config / constants / 配置和常量
  [L56–L120]  Core algorithm / 核心算法
  [L121–L160] Error handling / defensive code / 错误处理和防御性代码
  [L161–end]  Exports / public interface / 导出和公共接口
```

## Step 3.2 — Block-by-Block Annotation / 逐块注释

Work through each zone. For every non-trivial block / 对每个非平凡代码块：

1. Show the original code (do not modify it) / 展示原始代码（不要修改）
2. Apply the annotation format from `prompts/annotation.md` / 应用注释格式
3. THOUGHT layer must be plain language inner monologue / THOUGHT 层必须是平白语言的内心独白
4. Include severity rating for WHAT IF using the ladder in the spec / WHAT IF 使用规范中的严重性分级

**Hard rules / 硬性规则：**
- Never say "this is a standard pattern" without explaining why it's standard / 不能说"这是标准模式"而不解释
- Every WHY must name at least one alternative that was rejected / 每个 WHY 必须提到至少一个被拒绝的替代方案
- Every WHAT IF must use the 🟢/🟡/🔴 severity prefix / 每个 WHAT IF 必须使用严重性前缀
- THOUGHT must make sense to someone who has never seen this code before / THOUGHT 必须对从未见过这段代码的人也说得通

## Step 3.3 — Engineering Review / 工程评价

After annotating all files, write the review section / 注释完所有文件后：

```
## Engineering Review / 工程评价

### What this codebase does well / 做得好的地方
- [specific observation with file:line reference]

### Code smells / 坏味道
| Smell / 问题 | Location / 位置 | Impact / 影响 | Fix / 修复建议 |
|-------------|----------------|---------------|---------------|
| God function (200+ lines) | auth.ts:L45 | Hard to test | Split into 3 pure functions |

### If I were to refactor / 如果我来重构
Top 2–3 changes with before/after code snippets.
附 before/after 代码片段的前 2–3 条改进建议。
```

---

⏸ Output then stop. Wait for "continue" before Phase 4.
⏸ 输出后停止，等待用户回复"继续"再执行阶段 4。
