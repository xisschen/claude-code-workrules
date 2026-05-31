# Claude Code Workrules · AI编程实战铁律

> **用96000行对话、200+次commit、无数次"怎么又坏了"换来的AI编程行为准则。**
> *Battle-tested behavioral guidelines for AI-assisted coding — forged across 96,000 lines of LLM conversation, 200+ commits, and countless "why did that break?" moments.*

**不是泛泛的建议。每条规则背后都有一个具体的、花了几个小时甚至几天才爬出来的坑。**
*Not generic advice. Every rule has a scar behind it — a specific failure that cost hours or days before the rule existed.*

---

## 为什么需要这个？ · Why This Exists

LLM写代码很强，但会反复掉进相同模式的坑：*LLMs are powerful but fail in predictable, repeatable ways:*

| 失败模式 · Failure Mode | 例子 · Example |
|---|---|
| **API幻觉** · API Hallucination | Harmony patch编译通过但目标方法根本不存在——静默失效，无报错 *Compiles fine. Target method doesn't exist. Silently does nothing.* |
| **完成度错觉** · Completion Illusion | "80%做完了！"——数据模型+UI写好了，运行时逻辑全是空TODO *"80% done!" — data model + UI done, all runtime hooks are empty stubs.* |
| **画蛇添足** · Scope Creep | 顺便重构了隔壁文件、加了没用到的抽象层、改了没坏的东西 *Adding abstractions, refactoring adjacent code, "while I'm here" improvements.* |
| **沉没成本追涨** · Sunk Cost Chasing | 同一个方向试了第5次，毫无进展，但"感觉快了"——继续追 *Same direction, 5th attempt, no progress — keeps going because "almost there."* |
| **上下文失忆** · Context Amnesia | 对话压缩→关键发现丢失→下一轮重新踩同一个坑 *Conversation compressed → key discovery lost → same bug reintroduced next session.* |

这些问题不是LLM特有的。初级程序员也犯同样的错。但LLM犯得更快、规模更大——一个错误假设能在几秒内生成200行死代码。*These aren't LLM-specific. Junior developers do all of them. But LLMs do them faster and at scale — a bad assumption can generate 200 lines of dead code in seconds.*

---

## 5条铁律 · The 5 Rules

### Rule 0: 熔断规则 · Circuit Breaker ★ 最高优先级

**优先级高于所有其他规则、高于任何任务目标。** *Overrides all other rules and task objectives.*

- **同一方向连续3次测试无进展** → 立即停止。列事实（只写观察到的，不写推测）。找第一个无证据支持的假设。回滚。*3 consecutive attempts with no progress → STOP. List facts. Find first unverified assumption. Roll back.*
- **"昨天还能跑"** → 问题在今天的改动里。`git diff`，回滚非代码配置，二分定位。*"It worked yesterday" → problem is in today's changes. git diff. Roll back config changes. Bisect.*
- **"想改但不知道为什么"** → 不许改。先说清：观察到什么→推断出什么→所以要改什么。没有完整链条不动。*No "I want to change this but not sure why." Articulate observation → inference → proposed change first.*
- **用户说"越修越bug多"** → 硬停。回滚到任务前状态。重新理解需求。*User says "it's getting more broken" → HARD STOP. Roll back. Re-understand.*

触发后必须：停→列事实→找第一个错误→回滚→重新问用户。*Trip → Stop → List facts → Find first error → Roll back → Re-ask.*

### Rule 1: 先想再写 · Think Before Coding

**不要假设。不要隐藏困惑。主动暴露权衡。** *Don't assume. Don't hide confusion. Surface tradeoffs.*

- 明确陈述你的假设。不确定就问。*State assumptions. If uncertain, ask.*
- 多种解读？列出来，不要默默选一个。*Multiple interpretations? Present them.*
- 有更简单的方案？说出来。该反对就反对。*Simpler approach exists? Say so. Push back.*

### Rule 2: 极简优先 · Simplicity First

**最少代码解决问题。不写任何猜测性的东西。** *Minimum code. Nothing speculative.*

- 不写没被要求的功能。*No unrequested features.*
- 不为"万一以后要用"写抽象。*No abstractions for single-use code.*
- 200行能写成50行？重写。*200 lines → 50 lines? Rewrite.*

> *"这代码给senior看会不会觉得过度设计？"* 如果答案是"会"，简化。

### Rule 3: 手术刀改动 · Surgical Changes

**只碰必须碰的。只清理自己弄脏的。** *Touch only what you must. Clean up only your own mess.*

- 不"顺便优化"相邻代码。*Don't "improve" adjacent code.*
- 不重构没坏的东西。*Don't refactor unbroken things.*
- 每条改动行都能追溯到用户的需求。*Every changed line traces to the request.*

### Rule 4: 目标驱动执行 · Goal-Driven Execution

**定义可验证的成功标准。循环直到通过。** *Define verifiable success criteria. Loop until verified.*

- "加验证" → "为非法输入写测试，然后让它们通过" *"Add validation" → "Write tests for invalid inputs, then make them pass"*
- "修bug" → "写一个复现bug的测试，然后修到通过" *"Fix the bug" → "Write a test that reproduces it, then make it pass"*
- 多步任务给每一步标注验证点。*Multi-step tasks: state a plan with checkpoints.*

---

## 真的有在用吗？ · Does It Actually Work?

**用之前 · Before:**
- Harmony patch静默失效——编译通过但从未执行 *Silent Harmony patch failures — compiled but never fired*
- "80%完成"的系统里，80%是数据结构，缺失的20%是它们生效所需的一切 *"80% complete" systems where the 80% was data definitions*
- 6个UI面板用自定义暗黑科幻风写完→用户问"不应该像星露谷吗？"→全部重做 *6 UI panels in dark sci-fi style → "shouldn't this look like Stardew Valley?" → full rewrite*
- 同一个`castingPower`字段vs属性的bug在4轮独立会话中被"发现并修复" *Same field-vs-property bug discovered and "fixed" across 4 sessions*
- 两个Claude窗口独立写了同一功能→merge冲突 *Two windows wrote the same feature independently*

**用之后 · After:**
- 输出质量可预测 *Predictable output quality*
- 不必要的diff大幅减少 *Fewer unnecessary diffs*
- 静默失效在commit前被拦截 *Silent failures caught before commit*
- 双窗口协作零冲突 *Dual-window coordination with zero conflicts*
- 压缩后知识保留在文档中 *Knowledge preserved across compressed sessions*

---

## 仓库结构 · What's Inside

| 文件 · File | 内容 · What |
|---|---|
| `RULES.md` | 完整规则书——可直接拷进你的CLAUDE.md *The complete rulebook — copy into your CLAUDE.md* |
| `lessons-learned.md` | 血泪史：7个真实翻车案例 *War stories: 7 real failures behind the rules* |
| `dual-window-workflow.md` | 双Claude Code窗口协作协议 *Running two Claude Code windows without chaos* |
| `examples/harmony-traps.md` | 案例研究：6个编译通过但从未执行的API假设 *Case study: 6 API assumptions that compiled but did nothing* |

---

## 快速上手 · Quick Start

**A: 全部规则** — 把 `RULES.md` 拷进你项目的 `CLAUDE.md`

**B: 最小可用** — 只加 Rule 0 熔断规则，它最先拦住最严重的失败模式

**C: 按需合并** — 每条规则独立，缺什么补什么

---

## 适用场景 · Who This Is For

- 用Claude Code / Cursor / Copilot做日常开发的人 *Daily AI-assisted coding*
- 做游戏Mod开发（Harmony patch / SMAPI / BepInEx 等反射框架）*Game modding with reflection-based patching*
- 用多个AI窗口并行开发需要协调的团队 *Multi-window AI coordination*
- 被LLM的"看起来做了其实没做"坑过的人 *Anyone burned by LLM completion illusions*

---

## 出处 · Origins

诞生于[星露谷物语](https://www.stardewvalley.net/) Mod开发——[SMAPI](https://smapi.io/) + Harmony patch，一个编译通过≠功能生效的领域。但里面的模式适用于任何AI辅助编程场景。*Born in Stardew Valley modding with SMAPI + Harmony patches — where compilation success ≠ runtime success. But the patterns apply universally.*

---

*"这些准则有效的标志：不必要的diff变少了、过度设计导致的返工变少了、澄清性问题出现在写代码之前而不是踩坑之后。"*

*"These guidelines are working if: fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes."*

---

**⭐ 有用就星标。坑过你的LLM，帮到下一个踩坑的人。** *Star if useful. The LLM that burned you can save the next person.*
