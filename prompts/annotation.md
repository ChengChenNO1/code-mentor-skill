# Code Annotation Format Spec / 代码注释格式规范

Every code block analyzed in Phase 3 must use this exact format.
阶段3中每个代码块必须使用此格式。

## Format / 格式

```
// ── ORIGINAL CODE ──────────────────────────────
<paste original code here>

// 💭 THOUGHT: <developer inner monologue — "I wrote this because I needed X, and I considered Y but...">
//             <开发者内心独白 — "我写这段代码是因为我需要X，我考虑过Y但是...">
// 📌 WHAT:    <one line — what this code does in plain English / 这段代码做什么>
// 🤔 WHY:     <why this approach over alternatives / 为什么用这个方法而不是其他>
// ⚠️  WHAT IF: <what breaks or changes if this line/block is removed / 去掉会发生什么>
// 🔍 EDGE:    <edge cases, boundary conditions, implicit assumptions / 边界条件和隐式假设>
```

## Rules / 规则

### THOUGHT layer (new) / THOUGHT 层（新增）

The inner monologue of the developer at the moment they wrote this code.
这是开发者在写这段代码时的内心独白。

Write it as first-person plain language, like you're telling a friend:
用第一人称平易近人的语言写，就像在和朋友说话：

- "I needed the user's login to survive app restarts, so..."
- "I realized if two requests came in at the same time, they'd both..."  
- "At first I just used a simple variable, but then I saw that..."

NOT technical jargon. NOT "this implements a mutex pattern." 
Instead: "I realized if the user switched tabs really fast, two requests could race each other and give weird results."

不要技术术语，不要"这实现了互斥锁模式"。
而是："我发现如果用户快速切换标签，两个请求会同时发出，结果会乱"。

### Other layers / 其他层规则

1. **Never translate syntax** — "this sets x to 5" is useless. Explain intent.
   **不要翻译语法** — "这将 x 设为 5" 没有价值，解释意图。

2. **WHY must name alternatives** — "we use a Map instead of an Array because lookup is O(1) vs O(n)"
   **WHY 必须提到其他选项** — "用 Map 而不是 Array 是因为查找是 O(1) 而非 O(n)"

3. **WHAT IF must be concrete** — name the exact failure mode, not "it might break"
   **WHAT IF 必须具体** — 说明确切的失败模式，不能说"可能会出问题"

4. **EDGE must include the happy path assumption** — "assumes input is never null — caller must guarantee this"
   **EDGE 要包含隐式假设** — "假设输入永远不为 null，调用方必须保证这一点"

## Example / 示例

```typescript
// ── ORIGINAL CODE ──────────────────────────────
const result = await Promise.all(tasks.map(t => process(t)))

// 💭 THOUGHT: I had 5 tasks to process and doing them one-by-one felt slow in testing.
//             Then I realized they don't depend on each other at all — so why wait?
//             I can kick them all off at the same time and just wait for the last one to finish.
//             我有5个任务要处理，一个一个做测试时感觉很慢。
//             后来发现它们之间完全不依赖——那为什么要等？
//             一起发出去，等最后一个完成就好了。

// 📌 WHAT:    Runs all tasks concurrently and waits for all to finish
//             并发执行所有任务，等待全部完成

// 🤔 WHY:     Tasks are independent — serial execution would be O(n × avg_latency).
//             Concurrency collapses that to O(max_single_latency).
//             任务相互独立，串行执行耗时是 O(n × 平均延迟)，并发只需 O(最慢单任务延迟)

// ⚠️  WHAT IF: If any task throws, Promise.all rejects immediately and other results are lost.
//             Use Promise.allSettled() if partial success is acceptable.
//             任意 task 抛出异常，Promise.all 立即 reject，其他结果丢失。

// 🔍 EDGE:    tasks=[] returns [] without error (intentional defense).
//             Extremely large arrays may exhaust connection pools.
//             tasks=[] 返回 [] 不报错。tasks 过多可能耗尽连接池。
```

## Severity Ladder for WHAT IF / WHAT IF 严重性分级

- 🟢 **Silent degradation** — behavior changes but no crash
- 🟡 **Runtime error** — throws at this call site
- 🔴 **Data corruption / security hole** — incorrect data written or auth bypassed
