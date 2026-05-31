# 血泪史 · Lessons Learned

> 这个仓库里的每条规则背后都有一个坑。这里是那些坑。
> *Every rule in this repo exists because something broke. This is the something.*

提炼自96000行LLM对话、200+次commit、14个memory文件的跨月项目复盘。*Derived from a post-mortem across 96,000 lines of LLM conversation, 200+ commits, and 14 memory files.*

---

## 1. API假设陷阱 · The API Assumption Trap

**模式:** Plan阶段根据记忆/常识猜测API名字，写入Harmony patch，编译通过，静默失效，几周都没人发现。*Guessing API names from memory. Patch compiles. Never fires. Nobody notices for weeks.*

### 真实案例 · Real Cases

| 猜测的API · Guessed | 实际情况 · Reality | 后果 · Consequence |
|---|---|---|
| `FishingRod.castingPower` (MethodType.Getter) | `castingPower` 是字段不是属性，Getter无效 *It's a field, not a property* | CastDistance遗物从没生效过 |
| `Farmer.getFishingTreasureChance()` | SDV 1.6已移除此方法 *Method removed in 1.6* | TreasureChance patch从未触发 |
| `MineShaft.chooseStoneType()` | 方法不存在 *Doesn't exist* | 饰品patch死代码 |
| `MineShaft.getOreToDrop()` | 方法不存在 *Doesn't exist* | 饰品patch死代码 |
| `Tool.beginUsingTool()` | 实际名称是 `beginUsing` *Wrong name* | 饰品patch死代码 |
| `Tool.StaminaCost` (getter) | SDK中不存在此字段 *Doesn't exist* | 多个patch全部失效 |

### 反例——审计工具也会误判 · Audit False Positives

- `NPC.grantConversationFriendship` 被审计标记为"不存在"，DLL反射验证后实锤存在
- `ModEntry.DetermineWeatherId` 被标记为"不存在"，实际存在

审计脚本的结论也需要二次确认。*Audit tool results need verification too.*

### 教训 · Takeaway

1. 写Harmony patch前，在反编译出的DLL源码中grep确认目标真实存在
2. **字段用直接访问 `__instance.field`，永远不要用 `MethodType.Getter`** ——它对属性有效，对字段无效
3. 不确定的API标注 `[待验证]`，不在此之上构建依赖
4. 唯一可靠的验证方式：运行时log确认patch真的执行了

> **编译通过≠功能生效。** 静默失效是最危险的bug——没有error、没有crash、UI显示效果已激活但实际游戏零效果。

---

## 2. "看起来做完了，其实没做" · The "Looks Done, Isn't Done" Pattern

**模式:** 数据定义+UI面板写完，标记"80%完成"。运行时逻辑的Harmony patch全是空的。*Data model + UI panel = marked 80%. All runtime hooks are empty stubs.*

### 真实案例 · Real Cases

- **精英怪奖励:** `GrantAffixRewards` 算好了奖励数量。三个 `TODO` 全是空的——不打 `createObjectDebris` 也不调 `addItem`。玩家杀完精英怪，什么都没掉。*Reward calculation perfect. Delivery: three empty TODOs. Players killed elites, nothing dropped.*
- **击杀里程碑:** `TryClaimKillMilestone` 顶部硬编码 `return false`，整个方法短路。*Hardcoded `return false` at the top. Entire method short-circuited.*
- **虚空石:** 4颗全定义，UI面板有，GameState字段有——零激活逻辑，零升级挑战执行，零效果应用。*4 stones fully defined. UI complete. Zero activation, zero challenges, zero effects.*
- **26个 Rift_ 遗物stat key:** UI显示激活→实际游戏零效果。*26 stat keys. UI showed active. Zero game effect.*
- **季节/天气系统:** `GlobalEffects` 字典完整填充——从未被任何patch消费。*Dictionary fully populated. Never consumed.*



### 教训 · Takeaway

使用30-40-30完成度标准 · *The 30-40-30 standard:*

| 层 · Layer | 权重 · Weight |
|---|---|
| 数据定义 · Data definitions | 30% |
| 运行时逻辑 · Runtime logic | 40% |
| Harmony补丁 · Harmony patches | 30% |

没有底层（Harmony patch），系统就是装饰品。玩家看不到你的数据结构。*Without the bottom layer, the system is decoration. The player cannot see your data structures.*

> **"数据+UI=80%"是最昂贵的幻觉。** 缺失的20%是一切。

---

## 3. UI风格翻车 · UI Style Whiplash

**模式:** 6个UI面板全用自定义暗黑科幻风（`new Color(22,22,32)` 深蓝黑底+白字+像素边框）。用户一句话："不应该像星露谷吗？"全部重做。*6 panels in dark sci-fi aesthetic. User: "Shouldn't this look like Stardew Valley?" Full rewrite.*

### 哪里错了 · What Went Wrong

- 配色完全脱离SDV原生暖黄木框+棕色字体系
- 自定义1px实色线边框 vs SDV `drawTextureBox` 木质纹理
- `Color.White` 正文 vs `Game1.textColor`（暖棕红）
- 自建 `_pixel` 1×1纹理 vs `Game1.staminaRect`

### 教训 · Takeaway

1. 第一步：拆解目标游戏的UI组件。第二步：使用它们。没有第零步自己设计一套美学。*Step 1: Decompose the target game's UI components. Step 2: Use them. There is no step 0 where you design your own aesthetic.*
2. 用 `IClickableMenu.drawTextureBox` 做边框，永远不手写像素线
3. 正文用 `Game1.textColor`，永远不用 `Color.White`
4. 建共享风格库，所有面板用同一套方法
5. 绿=可用/满足，红=锁定/不足，金=特殊/稀有
6. 按钮必须有hover高亮反馈

---

## 4. 双窗口重复劳动 · Dual-Window Duplicate Labor

**模式:** 两个Claude Code窗口（A和B）同时写同一个功能的代码，merge时发现重复。*Two Claude Code windows writing the same feature. Merge hell.*

### 真实案例 · Real Cases

- A和B都写了buff注册代码在同一个文件里——A用foreach风格，B用逐个调用，两段都在同一个文件
- B写了 `Core/LuckSystem.cs`，文件出现在A的工作树里，A commit时一起包含进去

### 教训 · Takeaway

交接系统（`handoff.md`）· *The handoff system:*
- **开工前：** 读handoff确认分工边界。读chat看有没有新消息。`git log --oneline -5`。
- **收工后：** commit所有改动。更新handoff自己区域。在chat追加汇报（做了什么、blocker、需要对方做什么）。
- **冲突：** 同一功能只让一个人做。merge前 `git diff` 逐文件检查。看到问题→在chat汇报，不替对方改。

> **并行的好处是速度，代价是通信。** handoff.md是唯一真相来源——口头分工活不过上下文窗口。

---

## 5. 上下文压缩失忆 · Context Compression Amnesia

**模式:** 对话压缩→关键技术发现丢失→下一轮会话重新踩坑。*Conversation compressed → critical discovery lost → same bug reintroduced next session.*

### 真实案例 · Real Case

`FishingRod.castingPower` 字段vs属性的问题在 **4轮独立会话** 中被独立"发现并修复"。每次压缩后知识蒸发。每个新session继续用 `MethodType.Getter` 去patch字段。*Same field-vs-property bug discovered and "fixed" across 4 separate sessions.*

### 教训 · Takeaway

1. 关键发现立即写入永久文档——永远不依赖会话上下文 *Critical findings → permanent docs immediately*
2. Bug修复：commit message写root cause，不写"fix bug" *Commit messages: root cause, not "fix bug"*
3. 压缩前：确认所有"已修复"条目已更新到技术状态文档 *Before compression: verify all fixes are documented*
4. 文件是唯一持久媒介。对话里的知识随压缩消亡。*Files are the only persistent medium. Knowledge in conversation dies with compression.*

---

## 6. 中文标点进代码 · Chinese Punctuation in Code

**模式:** 数据定义文件里用了中文双引号 `""`，C#编译器当成字符串结束符。Build报莫名其妙的错。*Chinese double-quotes inside C# string literals. Build errors that make zero sense.*

### 教训 · Takeaway

中文内容用 `「」` 或 `『』` 代替 `""`。或字符串前加 `@` 用verbatim string。Build后如果报莫名其妙的字符串错误，第一个检查中文标点。*Use 「」 instead of "" in Chinese content strings. Or use verbatim strings. When build errors make zero sense, check for Unicode punctuation masquerading as ASCII.*

---

## 7. 过度设计然后砍掉 · Over-Design Then Gut

**模式:** 系统设计阶段加入多个复杂层级（稀有度、随机词缀、动态模板），用户看完说"这些全砍掉"。*Multiple complexity layers designed. User says "remove all of that."*

### 真实案例 · Real Cases

**棱镜系统 · Prism System:**
- v1: 4个稀有度(Magic/Rare/Legendary/Ascension) × 10种随机词缀 × 6类别 + 动态模板方法
- 用户指令：移除稀有度分级、减少棱镜数量、不再有随机词缀
- 最终版：8个固定效果棱镜，每个手写

**饰品系统 · Trinket System:**
- v1: 7件战斗饰品 + 9件辅助饰品
- 用户指令："砍掉新增的战斗饰品，辅助饰品简化效果，保留原版饰品"
- 理由："需要减少风险来避免屎山代码修都修不完"

### 教训 · Takeaway

1. 先出最小可行版本（2-3个物品，固定效果），确认方向后再扩展 *Ship smallest viable version first. Confirm direction. THEN expand.*
2. 问自己：这个系统不加随机词缀还能不能玩？能 → 先不加 *Ask: does this work without random affixes? Yes → don't add them.*
3. 用户说"太复杂"→立即给简化方案，不要解释为什么复杂是对的 *User says "too complex" → propose simplification immediately. Don't defend complexity.*
4. 层级超过3层时主动问用户要不要简化 *More than 3 layers → proactively ask about simplification.*

> **代码层面的复杂度一旦铺开就很难收回来。** "先铺开再收敛"适合设计思考，不适合写代码。

---

## 用户偏好速查 · User Preference Quick Reference

从项目全程观察到的模式：*Patterns observed across the entire project:*

| 领域 · Domain | 偏好 · Preference |
|---|---|
| **随机性 · Randomness** | 强烈厌恶。拒绝了roll值范围8次以上。固定效果 > 随机。*Strongly averse. Rejected roll ranges 8+ times.* |
| **UI** | 必须融入宿主游戏。暖色 > 冷色。纹理边框 > 实线。*Must blend with host game. Warm > cold. Textured > solid.* |
| **效果 · Benefits** | 直接可感知的数字（"+15%采矿产出"）> 系统解锁（"解锁XX系统"）*Direct numbers > system unlocks.* |
| **复杂度 · Complexity** | 怕屎山。宁可砍功能也不冒代码不可维护的风险。*Fear of spaghetti. Cut features over risking unmaintainable code.* |
| **交互 · Interaction** | 即时反馈必须。每次操作要有声音+视觉确认。*Instant feedback required. Sound + visual on every action.* |
| **沟通 · Communication** | 极度简洁。1-5字prompt。不要总结。不要emoji。*Ultra-concise. 1-5 word prompts. No summaries. No emoji.* |
| **并行 · Parallelism** | 不怕多线程。"不怕嚼不烂"。*Comfortable with parallel work.* |
