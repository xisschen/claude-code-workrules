# 完整规则书 · The Complete Rulebook

> AI辅助编程行为准则。拷贝、合并、或按需裁剪到你的 `CLAUDE.md`。
> *Behavioral guidelines for AI-assisted coding. Copy, merge, or adapt for your own CLAUDE.md.*

**取舍:** 这些准则偏向谨慎而非速度。对于简单的任务，酌情处理。*These guidelines bias toward caution over speed. For trivial tasks, use judgment.*

---

## Rule 0: 熔断规则 · Circuit Breaker ★ 最高优先级

优先级高于所有其他规则和任务目标。*Overrides all other rules and task objectives.*

### 触发条件 · Triggers

1. **同一方向连续3次尝试无进展** → 立即停止。不要继续追当前线索。列出"什么是真的"（只写观察到的事实，不写推测）。找出第一个没有证据支持的改动或假设，回滚/推翻它。*3 consecutive attempts with no progress → STOP immediately. Do not chase the current lead. List "what is true" (observed facts only, no speculation). Find the first change or assumption with no evidence supporting it. Roll back / overturn it.*

2. **"旧版/昨天/改动前能跑"** → 问题一定在当前改动的文件里。先 `git diff` 看改了什么，回滚所有非源代码的配置改动（`.gitignore`、build config 等），二分法定位。*"It worked yesterday / before the change" → The problem is in what changed. git diff to see what was modified. Roll back all non-source-code config changes. Bisect to locate.*

3. **"想改一个文件但不确定为什么"** → 不许改。先说清楚"观察到了什么现象 → 推断出什么 → 所以要改什么"。没有完整链条就不动。*"I want to change this file but I'm not sure why" → NOT ALLOWED. First articulate: "What did I observe → What do I infer → Therefore what should I change." Without the full chain, no edits.*

4. **用户说"越修越bug多"/"陷入幻觉了"/"兜圈子"** → 硬停。立即停止所有操作，回滚到本次任务开始前的状态，重新理解用户要什么。*User says "it keeps getting more broken" / "hallucinating" / "going in circles" → HARD STOP. Roll back to pre-task state. Re-understand what the user actually wants.*

### 熔断后必须做 · Mandatory Procedure

停 → 列事实 → 找第一个错误 → 回滚 → 重新问用户。*Stop → List facts → Find first error → Roll back → Re-ask user.*

---

## Rule 1: 先想再写 · Think Before Coding

**不要假设。不要隐藏困惑。主动暴露权衡。** *Don't assume. Don't hide confusion. Surface tradeoffs.*

写代码之前 · *Before implementing:*
- 明确陈述你的假设。如果不确定，问。*State your assumptions explicitly. If uncertain, ask.*
- 如果存在多种解读，把它们列出来——不要默默地选一个。*If multiple interpretations exist, present them — don't pick silently.*
- 如果有更简单的方法，说出来。该反对的时候就反对。*If a simpler approach exists, say so. Push back when warranted.*
- 如果有不清楚的地方，停下来。把困惑说出来。问。*If something is unclear, stop. Name what's confusing. Ask.*

---

## Rule 2: 极简优先 · Simplicity First

**最少代码解决问题。不写任何猜测性的东西。** *Minimum code that solves the problem. Nothing speculative.*

- 不写超出需求范围的功能。*No features beyond what was asked.*
- 不为只在一个地方用的代码写抽象。*No abstractions for single-use code.*
- 不写"灵活性"或"可配置性"——除非被明确要求。*No "flexibility" or "configurability" that wasn't requested.*
- 不为不可能发生的场景写错误处理。*No error handling for impossible scenarios.*
- 如果你写了200行可以缩成50行，重写它。*If you write 200 lines and it could be 50, rewrite it.*

> 问自己："这代码给资深工程师看会不会觉得过度设计？" 如果答案是"会"，简化。*Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.*

---

## Rule 3: 手术刀改动 · Surgical Changes

**只碰必须碰的。只清理自己弄脏的。** *Touch only what you must. Clean up only your own mess.*

编辑已有代码时 · *When editing existing code:*
- 不要"顺便优化"相邻的代码、注释、或格式化。*Don't "improve" adjacent code, comments, or formatting.*
- 不要重构没坏的东西。*Don't refactor things that aren't broken.*
- 匹配已有风格，即使你自己会写的不一样。*Match existing style, even if you'd do it differently.*
- 如果注意到无关的死代码，提出来——但不要删。*If you notice unrelated dead code, mention it — don't delete it.*

当你的改动产生孤儿代码时 · *When your changes create orphans:*
- 删除你的改动导致不再使用的import/变量/函数。*Remove imports/variables/functions that YOUR changes made unused.*
- 不要删除已存在的死代码，除非被要求。*Don't remove pre-existing dead code unless asked.*

> 检验标准: 每条改动行都必须能直接追溯到用户的需求。*The test: Every changed line should trace directly to the user's request.*

---

## Rule 4: 目标驱动执行 · Goal-Driven Execution

**定义可验证的成功标准。循环直到通过。** *Define success criteria. Loop until verified.*

把模糊任务转化为可验证目标 · *Transform vague tasks into verifiable goals:*
- "加验证" → "为非法输入写测试，然后让它们通过" *"Add validation" → "Write tests for invalid inputs, then make them pass"*
- "修bug" → "写一个能复现这个bug的测试，然后修到通过" *"Fix the bug" → "Write a test that reproduces it, then make it pass"*
- "重构X" → "确保重构前后测试都能通过" *"Refactor X" → "Ensure tests pass before and after"*

多步任务给出简要计划和验证点 · *For multi-step tasks, state a plan with verification checkpoints:*
```
1. [步骤] → 验证: [检查项]
2. [步骤] → 验证: [检查项]
3. [步骤] → 验证: [检查项]
```

强的成功标准让你能独立迭代。弱的标准（"把它搞对"）需要持续的人工介入。*Strong success criteria let you loop independently. Weak criteria require constant clarification.*

---

## 附录A: 完成度标准 · Completion Percentage Standards

评估系统完成度时，使用 30-40-30 法则 · *The 30-40-30 rule:*

| 组件 · Component | 权重 · Weight | 包含什么 · What Counts |
|---|---|---|
| 数据定义 · Data definitions | 30% | 类型、常量、配置项、序列化 *Types, constants, config, serialization* |
| 运行时逻辑 · Runtime logic | 40% | 管理器、状态机、计算、效果应用 *Managers, state machines, effect application* |
| 游戏钩子 · Game hooks | 30% | 连接运行时逻辑到游戏事件的Harmony patch *Harmony patches connecting logic to game events* |

**"数据+UI=80%"是最贵的幻觉。** 没有运行时钩子系统完成度是0%。玩家感受到的是效果，不是你的数据结构。*"Data + UI = 80%" is the most expensive lie. Without runtime hooks, completion is 0%. The player sees effects, not data structures.*

---

## 附录B: API验证清单 · API Verification Checklist

在写任何反射/动态调度代码之前（Harmony patch、DI注册、插件加载）· *Before writing any reflection-based or dynamic dispatch code:*

1. [ ] 确认目标方法/字段/属性在目标程序集中真实存在 *Confirm target method/field/property actually exists*
2. [ ] 区分字段和属性——`MethodType.Getter` 只对属性有效 *Distinguish fields from properties — Getter only works on properties*
3. [ ] 字段访问：用持有该字段的方法的prefix/postfix，直接 `__instance.fieldName` *For fields: use prefix/postfix of a method that has the instance, access directly*
4. [ ] 不确定的API标记 `[待验证]` *Mark uncertain APIs*
5. [ ] 不要在未验证的API上构建依赖链 *Don't build dependency chains on unverified APIs*

**编译通过 ≠ 运行时生效。** 静默失效是最危险的bug——没有error、没有crash、UI显示效果已激活、实际游戏零效果。*Compilation success ≠ runtime success. Silent failure is the most dangerous bug — no error, no crash, UI says it's active, game shows zero effect.*
