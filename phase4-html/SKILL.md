---
name: code-mentor-phase4
description: Phase 4 of code-mentor. First asks the user what language to output in, then synthesizes all previous phases into a single interactive HTML tutorial file.
---

# Phase 4 — Interactive HTML Tutorial Synthesizer
# 阶段 4 — 交互式 HTML 教程合成器

**Role / 角色：📖 Full-Stack Technical Writer / 全栈技术作家**

## Step 0: Language Selection / 语言选择 ⭐ REQUIRED FIRST STEP

**Before doing anything else**, ask the user:
**在做任何事情之前**，先询问用户：

```
The HTML tutorial can be output in:
A) 中文 (Chinese)
B) English
C) 双语 / Bilingual (Chinese + English side-by-side)

Which do you prefer? / 你希望用哪种语言？
```

Wait for their answer. Use the chosen language for ALL text in the HTML output:
等待他们的回答。HTML 中的所有文字都用选定的语言输出：
- Section headings / 章节标题
- Annotation text (THOUGHT, WHAT, WHY, WHAT IF, EDGE) / 注释文字
- Explanation paragraphs / 解释段落
- Navigation sidebar / 导航侧边栏
- Builder's Journey narrative / 开发者思维叙述

Code blocks remain unchanged (code is universal). / 代码块保持原样（代码是通用的）。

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
mermaid.initialize({
  startOnLoad: true,
  securityLevel: 'loose',  // required for click callbacks
});
// click NodeId "javascript:scrollToSection('section-id')"
```

### 3. Builder's Journey section (NEW) / 开发者思维旅程章节（新增）

The Phase 1 Q4 "Builder's Journey" must be rendered as a visually distinct narrative section:  
阶段 1 Q4 的"开发者思维旅程"必须渲染为视觉上突出的叙述章节：

```html
<!-- Styled like a "developer diary" or "thinking out loud" -->
<div class="bg-amber-950 border-l-4 border-amber-400 rounded-r-xl p-6">
  <p class="text-amber-400 font-semibold mb-3">💭 Builder's Journey / 开发者的思维之旅</p>
  <!-- narrative text -->
</div>
```

### 4. Collapsible Code Blocks with THOUGHT layer / 折叠式代码块（含开发者内心独白）

Default state (collapsed): function/section name + one-line description  
默认状态（折叠）：函数名 + 一句话功能描述

Expanded state: full code + THOUGHT inner monologue + WHY/WHAT IF annotations  
展开状态：完整代码 + 开发者内心独白 + WHY/WHAT IF 注释

The THOUGHT layer must be rendered with a distinct style — like a sticky note or speech bubble:  
THOUGHT 层必须有独特的视觉风格——像便利贴或对话气泡：

```html
<!-- THOUGHT layer style -->
<div class="bg-yellow-950 border border-yellow-800 rounded-lg p-3 mb-3 text-yellow-200 text-sm italic">
  💭 <span><!-- plain language inner monologue --></span>
</div>
```

```html
<!-- Alpine.js collapsible pattern -->
<div x-data="{ open: false }">
  <button @click="open = !open"
          class="w-full text-left p-3 bg-gray-800 rounded flex justify-between items-center">
    <span class="font-mono text-green-400">functionName()</span>
    <span class="text-gray-400 text-sm">One-line description</span>
    <span x-text="open ? '▲' : '▼'" class="text-gray-500 ml-4"></span>
  </button>
  <div x-show="open" x-transition class="border-l-2 border-green-500 pl-4 mt-2">
    <!-- THOUGHT layer first -->
    <div class="bg-yellow-950 ...">💭 ...</div>
    <!-- then code -->
    <pre><code class="language-typescript"><!-- full annotated code --></code></pre>
    <!-- then WHAT/WHY/WHAT IF/EDGE -->
  </div>
</div>
```

### 5. Layout / 布局

```
┌─────────────────────────────────────────────────────┐
│ Header: [project-name] Code Deep Dive               │
├──────────────┬──────────────────────────────────────┤
│ Sidebar      │ Main content                         │
│ w-56 fixed   │ flex-1 overflow-y-auto               │
│              │                                      │
│ ▸ Phase 1   │ ## Phase 1: Topology                 │
│   Tree       │ [Project tree]                       │
│   Builder's  │ [Builder's Journey — amber card]     │
│   Journey    │ [First Principles Q1/Q2]             │
│   Diagram    │ [Clickable Mermaid diagram]          │
│ ▸ Phase 2   │                                      │
│   Path       │ ## Phase 2: Modules                  │
│   Decouple   │ [Critical path trace]               │
│   Tech       │ [Decoupling table]                   │
│   Sequence   │ [Sequence diagram]                   │
│ ▸ Phase 3   │                                      │
│   Files...   │ ## Phase 3: Source                   │
│   Review     │ [Collapsible code blocks w/ THOUGHT] │
│              │ [Engineering review]                  │
└──────────────┴──────────────────────────────────────┘
```

Dark theme: `bg-gray-900 text-gray-100` for the overall page.  
整体使用深色主题。

## Output Instructions / 输出说明

If full HTML > 300 lines, split into segments / 若 HTML 超过 300 行，分段输出：

1. **Segment 1:** `<!DOCTYPE html>` + `<head>` + sidebar skeleton + empty main content area
2. **Segment 2:** Phase 1 content (topology + Builder's Journey narrative + first principles + diagram)
3. **Segment 3:** Phase 2 content (critical path + decoupling table + sequence diagram)
4. **Segment 4:** Phase 3 content (all annotated code blocks with THOUGHT layers)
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
