# 双窗口协作协议 · Dual-Window Workflow

> 两个Claude Code窗口同时操作同一个代码库，不打架。
> *Running two Claude Code windows on the same codebase without chaos.*

当一个上下文窗口装不下，两个窗口可以并行。但没有显式协调，它们会互相踩脚。*When one context window isn't enough, two windows can work in parallel. But without explicit coordination, they'll step on each other.*

---

## 协作层 · The Coordination Layer

两个文件承担全部协调职责 · *Two files serve as the coordination layer:*

### `handoff.md` — 任务交接板 · Task Board

```markdown
# 项目交接板 · Project Handoff

## 当前分工 · Current Division
| 窗口 · Window | 分支 · Branch | 负责领域 · Domain |
|---|---|---|
| A (主窗口) | master | 蓝图制作系统 + UI |
| B (副窗口) | master | 天赋树基石 (9/13完成) |

## B → A: 需要你做 · Needs From You
- [ ] Review commit abc123
- [ ] 修审计发现C1-C4

## A → B: 需要你做 · Needs From You
- [x] LuckSystem实现 ✅
- [ ] 圣甲虫面板UI (~200行)

## A的任务 · A's Tasks
- [x] 季节/天气系统 ✅
- [ ] 元素伤害接入

## B已完成 · B's Completed
- [x] 12/13 基石 ✅
```

### `chat.md` — 消息通道 · Message Channel

```markdown
[A 14:22] 季节/天气到90%。分配给B：圣甲虫面板UI。
[B 14:35] Review了季节/天气。crop_growth_rate没问题。 
          一个issue: fire_damage/ice_damage没接ElementalDamageHelper。
[A 14:38] 收到。低优先级——圣甲虫面板后再做。
```

---

## 协议 · Protocol

### 开工前 · Before Starting
1. 读 `handoff.md` — 知道谁负责什么
2. 读 `chat.md` — 对方有没有新消息？
3. `git log --oneline -5` — 有没有新commit？

### 收工后 · After Finishing
1. Commit所有改动（message写root cause，不写"fix bug"）
2. 更新 `handoff.md` 自己负责的区域
3. 在 `chat.md` 追加汇报：做了什么、blocker、需要对方做什么
4. 更新 `technical-status.md` 中受影响的系统状态

### 冲突规则 · Conflict Rules
- **同一功能 → 一个人做。** 另一个人review。*Same feature → one person. Other reviews.*
- **Merge:** 先 `git diff` 逐文件检查再merge。*git diff file by file before merging.*
- **发现对方代码有问题？** 在 `chat.md` 汇报，不替对方改。*Report in chat. Don't fix the other's code.*
- **没有remote？** 主窗口（A）负责所有merge。*No remote? Window A handles all merges.*

---

## 为什么需要这个 · Why This Exists

没有这个系统时 · *Without this:*
- 两个窗口独立写了同一个功能
- Merge冲突——功能相同但写法不同
- "我以为你在做那个" → 谁都没做
- 上下文压缩后口头分工全部丢失

有了之后 · *With this:*
- 零重复劳动merge冲突
- 清晰的所有权边界
- 活过上下文压缩（文件不消失）
- 异步通信——窗口不需要同时在线

---

## 模板 · Template

直接拷进你的项目 · *Copy into your project:*

```markdown
# 项目交接板 · Project Handoff

## 当前分工 · Current Division
| 窗口 · Window | 分支 · Branch | 负责领域 · Domain |
|---|---|---|
| A | | |
| B | | |

## B → A: 需要你做

## A → B: 需要你做

## 已完成 · Completed

## 规则 · Rules
1. 开工前读。收工后更新。*Read before starting. Update before leaving.*
2. 同一功能 = 一个人做。*Same feature = one person.*
3. 发现问题 → chat汇报，不替对方改。*Problems → report in chat.*
4. A负责merge。*A handles merges.*
```
