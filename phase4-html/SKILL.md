---
name: code-mentor-phase4
description: Phase 4 of code-mentor. Synthesizes all previous phases into a single interactive HTML tutorial file. Called by code-mentor main skill after Phase 3.
---

# Phase 4 — Interactive HTML Tutorial Synthesizer
# 阶段 4 — 交互式 HTML 教程合成器

**Role / 角色：📖 Full-Stack Technical Writer / 全栈技术作家**

## Tech Stack / 技术栈 (CDN, no build step)

```html
<!-- Tailwind CSS — layout & utility styling -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Mermaid.js — architecture diagram rendering -->
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>

<!-- Prism.js — code syntax highlighting -->
<link href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/themes/prism-tomorrow.min.css" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/prism.min.js"></script>

<!-- Alpine.js — collapsible UI, no build needed -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3/dist/cdn.min.js"></script>
```

## Load Base Template / 加载基础模板

```bash
cat ~/.claude/skills/code-mentor/phase4-html/template.html
```

Use this as the skeleton. Fill in the `<!-- CONTENT -->` slots with Phase 1–3 output.  
使用此骨架，将阶段 1–3 的内容填入 `<!-- CONTENT -->` 占位符。

## Required Features / 必须实现的功能

### 1. Fixed Left Sidebar / 固定左侧导航

- Sticky sidebar, always visible on scroll / 滚动时始终可见
- Anchor links to each phase section / 锚点链接到每个阶段
- Active section highlighted as user scrolls / 随滚动高亮当前章节
- Collapsible sub-items per phase / 每个阶段有可折叠子项

### 2. Clickable Architecture Diagram / 可点击架构图

Every node in the Phase 1 Mermaid diagram must be clickable.  
阶段 1 的 Mermaid 图中每个节点必须可点击。

```javascript
// In mermaid.initialize config:
mermaid.initialize({
  startOnLoad: true,
  securityLevel: 'loose',  // required for click callbacks
});

// In the diagram source, add click handlers:
// click NodeId "javascript:scrollToSection('section-id')"
```

Clicking a node scrolls smoothly to the corresponding source analysis in Phase 3.  
点击节点平滑滚动到阶段 3 中对应的源码分析区域。

### 3. Collapsible Code Blocks / 折叠式代码块

Default state (collapsed): function/section name + one-line description  
默认状态（折叠）：函数名 + 一句话功能描述

Expanded state: full code + WHY/WHAT IF annotation  
展开状态：完整代码 + WHY/WHAT IF 注释

```html
<!-- Alpine.js collapsible pattern / Alpine.js 折叠模式 -->
<div x-data="{ open: false }">
  <button @click="open = !open"
          class="w-full text-left p-3 bg-gray-800 rounded flex justify-between">
    <span class="font-mono text-green-400">functionName()</span>
    <span class="text-gray-400 text-sm">One-line description</span>
    <span x-text="open ? '▲' : '▼'" class="text-gray-500"></span>
  </button>
  <div x-show="open" x-transition class="border-l-2 border-green-500 pl-4 mt-2">
    <pre><code class="language-typescript"><!-- full annotated code --></code></pre>
  </div>
</div>
```

### 4. Layout / 布局

```
┌─────────────────────────────────────────────────────┐
│ Header: [project-name] Code Deep Dive               │
├──────────────┬──────────────────────────────────────┤
│ Sidebar      │ Main content                         │
│ w-64 fixed   │ flex-1 overflow-y-auto               │
│              │                                      │
│ ▸ Phase 1   │ ## Phase 1: Topology                 │
│   Topology   │ [Clickable Mermaid diagram]          │
│ ▸ Phase 2   │ [First principles analysis]          │
│   Modules    │                                      │
│ ▸ Phase 3   │ ## Phase 2: Modules                  │
│   Source     │ [Sequence diagram]                   │
│              │ [Decoupling table]                   │
│              │                                      │
│              │ ## Phase 3: Source                   │
│              │ [Collapsible code blocks]            │
└──────────────┴──────────────────────────────────────┘
```

Dark theme: `bg-gray-900 text-gray-100` for the overall page.  
整体使用深色主题。

## Output Instructions / 输出说明

If full HTML > 300 lines, split into segments / 若 HTML 超过 300 行，分段输出：

1. **Segment 1:** `<!DOCTYPE html>` + `<head>` + sidebar skeleton + empty main content area
2. **Segment 2:** Phase 1 content block (topology + first principles + diagram)
3. **Segment 3:** Phase 2 content block (critical path + decoupling table + sequence diagram)
4. **Segment 4:** Phase 3 content block (all annotated code blocks)
5. **Segment 5:** JavaScript (scroll spy, Mermaid click handlers, smooth scroll)
6. **Final:** Confirm all segments merged and write the complete file

Write final file to project root / 最终写入项目根目录：
```
[project-name]-tutorial.html
```

---

⏸ After writing the file, output:
- File path: `./[project-name]-tutorial.html`
- Open command: `start [project-name]-tutorial.html` (Windows) or `open [project-name]-tutorial.html` (Mac/Linux)

⏸ 写入文件后，输出文件路径和打开命令，然后结束。
