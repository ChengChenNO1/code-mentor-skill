---
name: code-mentor-phase2
description: Phase 2 of code-mentor. Traces critical paths, analyzes module decoupling, and audits tech choices. Called by code-mentor main skill after Phase 1.
---

# Phase 2 — Module Connections & Engineering Design Logic
# 阶段 2 — 模块连接与工程设计逻辑

**Role / 角色：🔗 Systems Design Expert / 系统设计专家**

## Step 2.1 — Select the Critical Path / 选取关键路径

Pick the single most important business flow. Priority order / 优先级：
1. User authentication / 用户认证
2. Core data write (the main thing the app does) / 核心数据写入
3. Main trigger chain (the event that makes everything happen) / 主业务触发链

Trace it from trigger to final persistence / 从触发点追踪到最终落点：

```
Format / 格式:

[Trigger: user action / event / cron]
  └─▶ [File A : function_name() : line N]
        What happens: ...
        Data in:  { field: type }
        Data out: { field: type }
        Validation: ...
  └─▶ [File B : function_name() : line N]
        ...
  └─▶ [Final: DB write / response / event emit]
```

Read the actual files at the cited line numbers — do not guess.  
读取实际文件和行号，不要猜测。

## Step 2.2 — Decoupling Philosophy / 解耦哲学

Find at least 3 module boundaries (interface, API contract, event, dependency injection).  
找至少 3 处模块边界。

For each, fill this table / 每处填写：

| Boundary location | Type | Why cut here | Consequence if directly coupled |
|-------------------|------|--------------|--------------------------------|
| A ↔ B | REST API | Caller must not know DB schema | Schema change breaks all callers |
| 边界位置 | 类型 | 为何在此切割 | 若直接耦合的后果 |

Rule: "because it's cleaner" is not a valid reason. Name a concrete coupling consequence.  
规则："因为更整洁"不是有效理由，必须说明具体耦合后果。

## Step 2.3 — Tech Choice Autopsy / 选型复盘

For each major tech decision found in the code, answer / 对代码中每个重大技术决策：

```
Decision: [chose X over Y]
决策: [选择 X 而非 Y]

Evidence in code: [file:line where this choice is visible]
代码证据: [文件:行号]

Why X: [concrete technical reason]
为何选 X: [具体技术原因]

X becomes wrong when: [scale / use-case where Y would be better]
X 会失效的场景: [规模/用例]

Cost paid for X: [what you gave up]
为 X 付出的代价: [放弃了什么]
```

Cover at minimum / 至少覆盖：
- Database choice / 数据库选型
- Most significant third-party library / 最重要的第三方库
- Sync vs async / 同步与异步
- State management (if frontend) / 状态管理（如果是前端）

## Step 2.4 — Generate Module Diagram / 生成模块图谱

Generate a sequence diagram for the critical path traced in Step 2.1.  
为步骤 2.1 中追踪的关键路径生成时序图。

**If Gemini available:** call `~/.claude/skills/gemini-design/call-gemini.sh` with the `prompts/diagram.txt` template filled with TYPE=sequence and ANALYSIS=critical path summary.

**Otherwise:**
```bash
bash ~/.claude/skills/code-mentor/bin/gen-mermaid sequence
```
Then replace placeholder participants with real names from the code.  
用代码中真实名称替换占位参与者。

---

⏸ Output then stop. Wait for "continue" before Phase 3.
⏸ 输出后停止，等待用户回复"继续"再执行阶段 3。
