---
name: code-mentor-phase1
description: Phase 1 of code-mentor. Scans project topology and applies first-principles reasoning. Called by code-mentor main skill.
---

# Phase 1 — Project Topology & First Principles Modeling
# 阶段 1 — 项目拓扑与第一性原理建模

**Role / 角色：🏛 Chief Architect / 首席架构师**

## Step 1.1 — Run Topology Scanner / 运行拓扑扫描器

```bash
SKILL_DIR=$(dirname "$0" 2>/dev/null || echo "$HOME/.claude/skills/code-mentor")
bash "$SKILL_DIR/../bin/scan-project" .
```

If the script is not found, fall back to manual scan / 若脚本不存在，回退到手动扫描：

```bash
find . -type f \
  -not -path "*/node_modules/*" -not -path "*/.git/*" \
  -not -path "*/dist/*" -not -path "*/build/*" \
  -not -path "*/__pycache__/*" -not -path "*/.next/*" \
  | sort | head -150
```

Present the result as a formatted tree with these labels / 输出格式化结果：

```
📁 PROJECT TREE / 项目树
────────────────────────────────────
Entry point   / 入口文件:  [...]
Core framework/ 核心框架:  [...]
Key configs   / 关键配置:  [...]
Test coverage / 测试覆盖:  [N files found]
Build tooling / 构建工具:  [...]
────────────────────────────────────
```

## Step 1.2 — Read Core Files / 读取核心文件

Read the entry file + up to 3 most important modules before answering Q1–Q3.  
回答问题前，读取入口文件 + 最多 3 个核心模块。

## Step 1.3 — First Principles Questions / 第一性原理三问

Answer each question with 200+ words. Use concrete examples from the actual code.  
每个问题不少于 200 字，用实际代码中的具体例子。

---

**Q1 — Atomic Contradiction / 原子级矛盾**

What fundamental tension does this software exist to resolve?  
这个软件存在是为了消除什么本质摩擦？

Strip away all tech: databases, APIs, frameworks. What human or system problem remains?  
剥离所有技术细节，还剩下什么人类或系统问题？

Common patterns / 常见模式：
- Information asymmetry (A has data B needs) / 信息不对称
- State sync latency (multiple parties must agree on truth) / 状态同步延迟
- Resource contention (N requestors, M < N resources) / 资源争用
- Trust boundary enforcement (who can do what) / 权限边界

---

**Q2 — Architectural Inevitability / 架构必然性**

Why THIS architecture? What specific failure would occur without it?  
为什么是这个架构？没有它，系统会在哪里崩溃？

Format / 格式：
```
Current architecture: [name]
当前架构: [名称]

Without it, at [N] concurrent users / [X] data volume:
没有它，在 [N] 并发用户 / [X] 数据量时：
→ [specific failure scenario]
→ [具体失败场景]

The architecture prevents this by:
它通过以下方式阻止这种情况：
→ [mechanism]
```

---

**Q3 — Logical View Diagram / 逻辑视图**

Generate the project logical view diagram.  
生成项目逻辑视图图表。

**If Gemini is available** (check for `~/.claude/gemini-api-key`):  
**如果 Gemini 可用**（检查 `~/.claude/gemini-api-key` 是否存在）：

```bash
PROMPT_TEMPLATE=$(cat ~/.claude/skills/code-mentor/prompts/diagram.txt)
# Replace {{TYPE}} with "flowchart" and {{ANALYSIS}} with Q1+Q2 summary
# Then call: ~/.claude/skills/gemini-design/call-gemini.sh "$FILLED_PROMPT"
```

**Otherwise**, generate Mermaid directly using real node names from the project:  
**否则**，用项目真实名称生成 Mermaid：

```bash
bash ~/.claude/skills/code-mentor/bin/gen-mermaid flowchart
```

Customize the stub with actual layer names, services, and protocols found in the code.  
用代码中实际的层名、服务名和协议替换占位节点。

---

## Output Checklist / 输出检查清单

Before stopping, verify / 停止前检查：

- [ ] Project tree output with all labels filled / 项目树所有标签已填写
- [ ] Q1 answer: names the atomic contradiction, not just the domain / Q1: 说明了原子矛盾而非只描述业务
- [ ] Q2 answer: includes a concrete failure scenario with numbers / Q2: 包含有数字的具体失败场景
- [ ] Q3: diagram uses real names from the project, not placeholders / Q3: 图使用了项目真实名称

---

⏸ Output then stop. Wait for "continue" before Phase 2.
⏸ 输出后停止，等待用户回复"继续"再执行阶段 2。
