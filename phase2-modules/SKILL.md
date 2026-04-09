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

## Step 2.5 — Vibe Coder Maintenance Map / Vibe Coding 维护地图 ⭐ NEW

After Vibe Coding, AI often mixes concerns that belong in separate layers.  
Vibe Coding 之后，AI 经常把本该在不同层的东西混写在一起。

This step answers the practical question: "If I want to change X, what do I actually need to touch?"  
这一步回答最实际的问题：「我想改 X，我到底需要动哪些地方？」

**Why this matters for vibe coders / 为什么 Vibe Coder 需要这个：**

> In Vibe Coding, AI writes fast but may not respect layer boundaries.  
> You end up with SecureStore calls scattered in 10 components, or HTTP requests hardcoded inside buttons.  
> When you finally need to change something (new backend URL, different storage, add logging),  
> you discover you have to hunt through 30 files instead of changing one.  
>
> Vibe Coding 时 AI 写得快，但不一定遵守层边界。  
> 你可能发现 SecureStore 散落在 10 个组件里，或者 HTTP 请求直接写在按钮的 onPress 里。  
> 等你想改一个东西（换后端地址、换存储方式、加日志），才发现要翻 30 个文件。

For each module boundary found in Step 2.2, generate one maintenance row.  
Minimum 4 rows. Every row must cite a real `file:line` as evidence — no guessing.  
每处模块边界生成一行，至少 4 行，每行必须引用真实的 `文件:行号`。

| 你想要… | 只需要改… | 完全不用动… | 边界证据 |
|---------|-----------|------------|---------|
| 换一种 token 存储方式 | `lib/api.ts` 里的 SecureStore 调用 | 所有页面组件 | `api.ts:L12` 是唯一调 SecureStore 的地方 |
| 给所有 HTTP 请求加日志 | `lib/api.ts` 的 `post()`/`get()` 函数 | 存储层、页面 | 所有请求必经这两个函数 |
| 改后端接口 URL | `lib/api.ts` 的 `BASE_URL` 常量 | UI 组件、状态管理 | URL 只在 api.ts 集中出现 |
| 改宠物阶段升级算法 | `server/routes/pet.js` 的 `calcStage()` | 客户端所有代码 | 服务端统一计算，客户端只展示结果 |

*(Replace with rows derived from this project's actual boundaries.)*  
*(用本项目实际边界替换上面的示例行。)*

**Vibe Coding 陷阱警告 / Vibe Coding Trap Warning:**

For any boundary that AI **commonly violates**, add a warning like:  
对于 AI 常见违规的边界，加一条警告：

```
⚠️ Vibe Coding 陷阱: AI 可能把 SecureStore 直接写进页面组件。
   如果发生了，换存储方式时你需要改 [N] 个组件而不是 1 个文件。
   检查方法: grep -r "SecureStore" app/ — 理想结果只有 lib/api.ts 出现。
```

Write one trap warning per boundary where you find AI violations in this codebase.  
Grep the actual code to verify — if it's clean, say so.  
用 grep 验证实际代码，如果没有问题就说"此项目边界干净"。

---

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
