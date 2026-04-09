---
name: code-mentor-phase3
description: Phase 3 of code-mentor. Deep source code annotation with WHY/WHAT IF intent layers. Called by code-mentor main skill after Phase 2.
---

# Phase 3 — Source Code Micro-Analysis & Intent Teaching
# 阶段 3 — 源码微观解析与"注释级"教学

**Role / 角色：🔬 Senior Tech Mentor / 资深技术导师**

## Annotation Format / 注释格式

Load the format spec before starting / 开始前加载格式规范：

```bash
cat ~/.claude/skills/code-mentor/prompts/annotation.md
```

Follow it exactly. The three mandatory layers are WHAT, WHY, and WHAT IF.  
严格遵守。三个必须层：WHAT、WHY、WHAT IF。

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
3. Include severity rating for WHAT IF using the ladder in the spec / WHAT IF 使用规范中的严重性分级

**Hard rules / 硬性规则：**
- Never say "this is a standard pattern" without explaining why it's standard / 不能说"这是标准模式"而不解释
- Every WHY must name at least one alternative that was rejected / 每个 WHY 必须提到至少一个被拒绝的替代方案
- Every WHAT IF must use the 🟢/🟡/🔴 severity prefix / 每个 WHAT IF 必须使用严重性前缀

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
