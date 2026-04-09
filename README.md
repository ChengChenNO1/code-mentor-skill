# code-mentor — First Principles Project Deep Dive
# code-mentor — 第一性原理项目拆解

> A Claude Code skill that acts as a senior software architect + technical mentor.  
> 一个让 Claude 化身资深架构师与技术导师的 skill，带你用第一性原理吃透任意项目。

---

## What It Does / 它做什么

Four sequential phases, each waiting for your confirmation before proceeding.  
四个阶段严格顺序执行，每阶段结束等待你确认再继续。

| Phase | Role | Output |
|-------|------|--------|
| 1 — Topology | 🏛 Chief Architect | Project tree + first-principles analysis + logical view |
| 2 — Modules | 🔗 Systems Expert | Critical path + decoupling philosophy + tech choice autopsy |
| 3 — Source | 🔬 Tech Mentor | Block-by-block WHY/WHAT IF annotation + engineering review |
| 4 — HTML | 📖 Technical Writer | Interactive single-file tutorial with clickable diagrams |

---

## Install / 安装

```bash
# Copy to your Claude skills directory / 复制到 Claude skills 目录
cp -r code-mentor ~/.claude/skills/

# Or clone directly / 或直接克隆
git clone https://github.com/ChengChenNO1/code-mentor-skill ~/.claude/skills/code-mentor
```

---

## Usage / 使用方法

Navigate to any project, then say / 进入任意项目目录后说：

```
/code-mentor
```

Or trigger naturally / 或自然语言触发：
- "Help me deeply understand this project" / "帮我吃透这个项目"
- "Explain this codebase from first principles" / "第一性原理讲解这个项目"
- "Walk me through this code" / "带我读懂这个代码"

---

## Structure / 目录结构

```
code-mentor/
├── SKILL.md                  ← Main orchestrator / 主编排 skill
├── README.md                 ← This file
├── VERSION                   ← Version tracking
├── phase1-topology/
│   └── SKILL.md              ← Phase 1: Project topology & first principles
├── phase2-modules/
│   └── SKILL.md              ← Phase 2: Module connections & design logic
├── phase3-source/
│   └── SKILL.md              ← Phase 3: Source code micro-analysis
├── phase4-html/
│   ├── SKILL.md              ← Phase 4: Interactive HTML tutorial
│   └── template.html         ← Base HTML template with CDN imports
├── bin/
│   ├── scan-project          ← Bash: scans project topology
│   └── gen-mermaid           ← Bash: generates Mermaid diagram stubs
└── prompts/
    ├── diagram.txt           ← Gemini prompt template for architecture diagrams
    └── annotation.md         ← Code annotation format spec
```

---

## Requirements / 依赖

- Claude Code CLI
- Optional: `/gemini-design` skill (for visual diagram generation)
- Optional: Gemini API key at `~/.claude/gemini-api-key`

---

## License

MIT
