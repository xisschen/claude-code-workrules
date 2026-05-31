# Claude Code Workrules

> Battle-tested behavioral guidelines for AI-assisted coding.
> Forged across 96,000 lines of LLM conversation, 200+ commits, and countless "why did that break?" moments.

**Not generic advice.** Every rule has a scar behind it — a specific failure that cost hours or days before the rule existed.

---

## The Problem

LLMs are powerful but fail in predictable, repeatable ways:

| Failure Mode | Example |
|---|---|
| **API hallucination** | Writing Harmony patches against methods that don't exist. Compiles fine. Silently does nothing. |
| **Completion illusion** | "80% done!" — data model + UI done, but all runtime hooks are empty `TODO` stubs |
| **Scope creep** | Adding abstractions, refactoring adjacent code, "while I'm here" improvements |
| **Sunk cost chasing** | Same direction, 5th attempt, no progress — keeps going because "almost there" |
| **Context amnesia** | Conversation compressed → key discovery lost → same bug reintroduced next session |

These aren't LLM-specific. Junior developers do all of them. But LLMs do them *faster and at scale* — a bad assumption can generate 200 lines of dead code in seconds.

## The Solution: 5 Rules with Teeth

### Rule 0: Circuit Breaker (熔断规则) ★

The nuclear option. Highest priority — overrides all other rules and task objectives.

- **3 consecutive attempts with no progress** → STOP immediately. Do not chase the current lead.
- **"It worked yesterday"** → Problem is in today's changes. `git diff`, roll back non-code config changes, bisect.
- **"I want to change this file but I'm not sure why"** → NOT ALLOWED. State: observation → inference → proposed change. No chain, no edit.
- **User says "it's getting more broken"** → HARD STOP. Roll back to pre-task state. Re-understand requirements.

When the breaker trips: Stop → List facts (observations only, no speculation) → Find first unverified assumption → Roll back → Re-ask user.

### Rule 1: Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

- State assumptions explicitly. If uncertain, ask.
- Multiple interpretations? Present them — don't pick silently.
- Simpler approach exists? Say so. Push back when warranted.
- Something unclear? Stop. Name what's confusing. Ask.

### Rule 2: Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

> *"Would a senior engineer say this is overcomplicated?"* — If yes, simplify.

### Rule 3: Surgical Changes

**Touch only what you must. Clean up only your own mess.**

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- Remove imports/variables that YOUR changes made unused. Leave pre-existing dead code alone.

> *The test:* Every changed line should trace directly to the user's request.

### Rule 4: Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform vague tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a plan with verification checkpoints. Strong success criteria let you loop independently; weak criteria require constant hand-holding.

---

## Does It Actually Work?

**Before these rules (from the retrospective):**
- Silent Harmony patch failures — compiled but never fired because APIs didn't exist
- "80% complete" systems where the 80% was data definitions and the missing 20% was *everything that made them work*
- 6 UI panels built in custom dark sci-fi style → user said "shouldn't this look like Stardew Valley?" → full rewrite
- Same `castingPower` field-vs-property bug discovered and "fixed" in 4 separate sessions because context compression erased it each time
- Two Claude windows writing the same feature independently → merge conflicts on identical logic

**After:**
- Predictable output quality
- Fewer unnecessary diffs
- Silent failures caught before commit (API verification step)
- Dual-window coordination with zero conflicts
- Knowledge preserved across compressed sessions (mandatory documentation updates)

---

## Repository Structure

| File | What |
|---|---|
| `RULES.md` | The complete rulebook — copy into your CLAUDE.md |
| `lessons-learned.md` | War stories: every rule exists because something broke |
| `dual-window-workflow.md` | Running two Claude Code windows without chaos |
| `examples/harmony-traps.md` | Case study: 6 API assumptions that compiled but did nothing |

---

## Quick Start

**Option A: Full ruleset**
Copy the relevant sections from `RULES.md` into your project's `CLAUDE.md`.

**Option B: Minimum viable**
Add just the Circuit Breaker (Rule 0) — it catches the worst failure modes first.

**Option C: Merge with existing**
If you already have a CLAUDE.md, merge the rules that fill your gaps. The rules are modular — each stands alone.

---

## Origins

Developed for [Stardew Valley](https://www.stardewvalley.net/) modding with [SMAPI](https://smapi.io/) and Harmony patches — a domain where:
- Compilation success ≠ runtime success (reflection-based patching)
- 1280×720 minimum resolution constrains every UI decision
- Mod compatibility means every hook must coexist with unknown other mods

But the patterns apply to any AI-assisted coding workflow. The failure modes are universal.

---

*"These guidelines are working if: fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes."*
