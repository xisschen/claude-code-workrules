# Dual-Window Workflow

> Running two Claude Code windows on the same codebase without chaos.

When one context window isn't enough, two windows can work in parallel. But without explicit coordination, they'll step on each other.

---

## The Setup

Two files serve as the coordination layer:

### `handoff.md` — Task Board

```
# Project Handoff

## Current Division
| Window | Branch | Domain |
|--------|--------|--------|
| A (main) | master | Blueprint crafting + UI |
| B (side) | master | Talent tree keystones (9/13 done) |

## B → A: Needs From You
- [ ] Review commit abc123
- [ ] Fix audit findings C1-C4

## A → B: Needs From You
- [x] Implement LuckSystem ✅
- [ ] Scarab panel UI (~200 lines)

## A's Tasks (this window)
- [x] Season/weather system ✅
- [ ] Elemental damage integration

## B's Completed
- [x] 12/13 keystones ✅
```

### `chat.md` — Message Channel

```
[A 14:22] Season/weather at 90%. Assigned B: Scarab panel UI.
[B 14:35] Reviewed season/weather. crop_growth_rate looks good. 
          One issue: fire_damage/ice_damage not connected to ElementalDamageHelper.
[A 14:38] Noted. Low priority — will do after Scarab panel.
```

---

## Protocol

### Before Starting Work
1. Read `handoff.md` — know who owns what
2. Read `chat.md` — any new messages from the other window?
3. `git log --oneline -5` — any new commits?

### After Finishing Work
1. Commit all changes (descriptive message with root cause, not "fix bug")
2. Update `handoff.md` for your domain
3. Append to `chat.md`: what you did, blockers, what you need from the other window
4. Update `technical-status.md` with affected system states

### Conflict Rules
- **Same feature → one person.** Other person reviews.
- **Merge:** `git diff` file by file before merging.
- **Spot a problem in the other's code?** Report in `chat.md`. Don't fix it yourself.
- **No remote?** Main window (A) handles all merges.

---

## Why This Exists

Without this:
- Both windows write the same feature independently
- Merge conflicts on functionally identical but syntactically different code
- "I thought you were doing that" → neither did it
- Context compression erases verbal task assignments

With this:
- Zero merge conflicts from duplicate work
- Clear ownership boundaries
- Survives context compression (files persist)
- Async communication — windows don't need to be active simultaneously

---

## Template

Copy this into your project:

```markdown
# Project Handoff

## Current Division
| Window | Branch | Domain |
|--------|--------|--------|
| A | | |
| B | | |

## B → A: Needs From You

## A → B: Needs From You

## Completed

## Rules
1. Read before starting. Update before leaving.
2. Same feature = one person.
3. Problems → report in chat, don't fix the other's code.
4. A handles merges.
```
