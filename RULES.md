# The Rulebook

Complete behavioral guidelines for AI-assisted coding. Copy, merge, or adapt for your own `CLAUDE.md`.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

---

## Rule 0: Circuit Breaker (Highest Priority)

Priority above all other rules and task objectives.

### Triggers

1. **3 consecutive attempts, no progress** → STOP immediately. Do not chase the current lead. List "what is true" (observed facts only, no speculation). Find the first change or assumption with no evidence supporting it. Roll back / overturn it.

2. **"It worked yesterday / before the change"** → The problem is in what changed. `git diff` to see what was modified. Roll back all non-source-code config changes (`.gitignore`, build config, etc.). Bisect to locate.

3. **"I want to change this file but I'm not sure why"** → NOT ALLOWED. First articulate: "What did I observe → What do I infer → Therefore what should I change." Without the full chain, no edits.

4. **User says "it keeps getting more broken" / "hallucinating" / "going in circles"** → HARD STOP. Roll back to pre-task state. Re-understand what the user actually wants.

### Mandatory Procedure When Breaker Trips

Stop → List facts → Find first error → Roll back → Re-ask user.

---

## Rule 1: Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

---

## Rule 2: Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

> Ask yourself: *"Would a senior engineer say this is overcomplicated?"* If yes, simplify.

---

## Rule 3: Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

> The test: Every changed line should trace directly to the user's request.

---

## Rule 4: Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

## Appendix: Completion Percentage Standards

When evaluating system completion, use the 30-40-30 rule:

| Component | Weight | What Counts |
|---|---|---|
| Data definitions | 30% | Types, constants, config entries, serialization |
| Runtime logic | 40% | Managers, state machines, calculations, effect application |
| Harmony patches | 30% | Hooks that connect runtime logic to game events |

**"Data + UI = 80%" is a dangerous illusion.** Without Harmony patches, a system's completion is 0%. The player sees effects, not data structures.

Before claiming a percentage: can a player *feel* the system working in-game? If no, it's not 80%.

---

## Appendix: API Verification Checklist

Before writing any reflection-based or dynamic dispatch code (Harmony patches, DI registration, plugin loading):

1. [ ] Confirm the target method/field/property actually exists in the target assembly
2. [ ] Distinguish fields from properties — `MethodType.Getter` only works on properties
3. [ ] For field access: use a method prefix/postfix and access `__instance.fieldName` directly
4. [ ] Mark uncertain APIs with `[待验证]` (pending verification)
5. [ ] Do not build dependency chains on unverified APIs

**Compilation success ≠ runtime success.** Silent failure is the most dangerous bug — no error, no crash, the UI says it's active, but the game shows zero effect.
