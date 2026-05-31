# Lessons Learned

> Every rule in this repo exists because something broke. This is the something.

Derived from a post-mortem of 96,000 lines of LLM conversation, 200+ commits, and 14 memory files across a multi-month Stardew Valley modding project.

---

## 1. The API Assumption Trap

**Pattern:** In the planning phase, the LLM guesses API names from memory/common sense. The Harmony patch compiles. It never fires. Nobody notices for weeks.

### Real Cases

| Guessed API | Reality | Consequence |
|---|---|---|
| `FishingRod.castingPower` (MethodType.Getter) | `castingPower` is a field, not a property. Getter silently fails. | CastDistance relic never worked |
| `Farmer.getFishingTreasureChance()` | Method removed in SDV 1.6 | TreasureChance patch never fired |
| `MineShaft.chooseStoneType()` | Method doesn't exist | Trinket patch dead |
| `MineShaft.getOreToDrop()` | Method doesn't exist | Trinket patch dead |
| `Tool.beginUsingTool()` | Actually named `beginUsing` | Trinket patch dead |
| `Tool.StaminaCost` (getter) | Field doesn't exist in SDK | Multiple patches dead |

### The Counter-Example

Audit scripts can also be wrong:
- `NPC.grantConversationFriendship` was flagged as "doesn't exist" — DLL reflection later confirmed it does
- `ModEntry.DetermineWeatherId` flagged as missing — also exists

### Fix

1. Before writing any Harmony patch, grep the actual decompiled DLL for the target method/field/property
2. Fields use direct access via `__instance`, never `MethodType.Getter`
3. Mark uncertain APIs explicitly — don't build on unverified foundations
4. Audit tools have false positives too — verify before acting on audit results

**Takeaway:** Harmony patches that "compile" can be dead on arrival. The only verification is runtime logging that the prefix/postfix actually executed.

---

## 2. The "Looks Done, Isn't Done" Pattern

**Pattern:** Data model + UI panel = marked 80% complete. But all runtime hooks are empty stubs.

### Real Cases

- **Elite monster rewards:** `GrantAffixRewards` calculated reward quantities perfectly. Three `TODO` stubs where `createObjectDebris` and `addItem` should have been. Players killed elites, nothing dropped.
- **Kill milestones:** `TryClaimKillMilestone` had `return false` hardcoded at the top. Entire method short-circuited.
- **Void stones:** 4 stones fully defined. UI panel complete. GameState fields allocated. Zero activation logic, zero upgrade challenges, zero effect application.
- **26 `Rift_` relic stat keys:** UI showed them as active. Zero game effect.
- **Season/weather system:** `GlobalEffects` dictionary fully populated. Never consumed by any patch.

### Fix

The 30-40-30 completion standard:

| Layer | Weight |
|---|---|
| Data definitions | 30% |
| Runtime logic (managers, state machines) | 40% |
| Harmony patches (game hooks) | 30% |

Without the bottom layer, the system is decoration. The player cannot see your data structures.

**Takeaway:** "Data + UI = 80%" is the most expensive lie in mod development. The missing 20% is everything.

---

## 3. UI Style Whiplash

**Pattern:** Built 6 UI panels in a custom dark sci-fi aesthetic (`new Color(22,22,32)` deep blue-black + white text + pixel borders). User's response: "Shouldn't this look like Stardew Valley?"

### What Went Wrong

- Colors completely disconnected from SDV's warm wood-frame + brown typography
- Custom 1px solid-line borders instead of `drawTextureBox` wood-grain textures
- `Color.White` for body text instead of `Game1.textColor` (warm brown-red)
- Custom `_pixel` 1×1 textures instead of `Game1.staminaRect`

### Fix

1. Study the target game's UI patterns BEFORE designing
2. Use `IClickableMenu.drawTextureBox` for borders — never custom pixel lines
3. Use `Game1.textColor` for body text — never `Color.White`
4. Build a shared style library, reference it from all panels
5. Green = available/sufficient, Red = locked/insufficient, Gold = special/rare

**Takeaway:** Game mod UI step 1 is decomposing the original game's UI components. Step 2 is using them. There is no step 0 where you design your own aesthetic.

---

## 4. Dual-Window Duplicate Labor

**Pattern:** Two Claude Code windows (A and B) working on the same codebase simultaneously. Both write the same feature. Merge hell ensues.

### Real Cases

- A and B both wrote buff registration code in the same file — A used `foreach`, B used individual calls. Both blocks landed in the same file.
- B wrote `Core/LuckSystem.cs`. File appeared in A's worktree. A committed it too.

### Fix

The handoff system (`handoff.md`):
- **Before starting:** Read handoff for division of labor. Check `chat.md` for new messages. `git log --oneline -5`.
- **After finishing:** Commit all changes. Update handoff with your area. Append to chat with summary + blockers + what you need.
- **Conflicts:** Same feature → one person. Merge → `git diff` file by file. Spot problems → report in chat, don't fix the other person's code.

**Takeaway:** Parallel work benefit is speed. Cost is communication overhead. `handoff.md` is the single source of truth — verbal task division doesn't survive context windows.

---

## 5. Context Compression Amnesia

**Pattern:** Conversation compressed → critical technical discovery lost → same bug reintroduced in the next session.

### Real Case

The `FishingRod.castingPower` field-vs-property issue was independently discovered and "fixed" across **4 separate sessions**. Each time the context was compressed, the knowledge evaporated. Each new session tried `MethodType.Getter` again.

### Fix

1. Critical findings go into permanent documentation immediately — never rely on conversation context
2. Bug fixes: commit message must contain root cause, not "fix bug"
3. Before compression: verify all "fixed" items are updated in technical docs
4. After fix: the documentation is the artifact, not the chat message

**Takeaway:** Knowledge that only exists in conversation dies with compression. Files are the only persistent medium.

---

## 6. Chinese Punctuation in C# Strings

**Pattern:** Chinese double-quotes `""` inside C# string literals are parsed as string terminators. Build errors that make no sense until you spot them.

### Fix

Use `「」` or `『』` instead of `""` in Chinese content strings. Or use verbatim strings (`@"..."`).

**Takeaway:** When build errors make zero sense, check for Unicode punctuation masquerading as ASCII.

---

## 7. Over-Design Then Gut

**Pattern:** System designed with multiple complexity layers (rarity tiers, random affixes, dynamic templates). User sees it and says "remove all of that."

### Real Cases

**Prism system:**
- v1: 4 rarity tiers (Magic/Rare/Legendary/Ascension) × 10 random affix types × 6 categories + dynamic template methods
- User: "Remove rarity tiers. Reduce prism count. No more random affixes."
- Final: 8 fixed-effect prisms, each hand-designed

**Trinket system:**
- v1: 7 new combat trinkets + 9 utility trinkets
- User: "Cut the combat ones. Simplify utility effects. Keep vanilla trinkets."
- Reason given: "Need to reduce risk so we don't end up with spaghetti code we can never fix"

### Fix

1. Ship the smallest viable version first (2-3 items, fixed effects)
2. Get user confirmation, THEN expand
3. Ask: "Does this system work without random affixes?" If yes → don't add them
4. User says "too complex" → immediately propose simplification. Don't defend the complexity.

**Takeaway:** "Build wide then trim" works for design thinking, not for code. Code complexity, once spread, is hard to contain.

---

## User Preferences Reference

Patterns observed across the project that shaped the rules:

| Domain | Preference |
|---|---|
| **Randomness** | Strongly averse. Rejected roll ranges 8+ times. Fixed effects > random. |
| **UI** | Must blend with host game. Warm colors > cold. Textured borders > solid lines. |
| **Benefits** | Direct, perceivable numbers ("+15% mining yield") > system unlocks ("unlocks X system") |
| **Complexity** | Fear of spaghetti. Prefers cutting features over risking unmaintainable code. |
| **Interaction** | Instant feedback required. Sound + visual confirmation on every action. |
| **Communication** | Ultra-concise. 1-5 word prompts typical. No summaries. No emoji. |
| **Parallelism** | Comfortable with multi-threaded work. "Not afraid of biting off more than I can chew." |
