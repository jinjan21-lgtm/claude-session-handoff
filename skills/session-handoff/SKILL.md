---
name: session-handoff
description: Use when resuming a prior session's project context (PLAN/WORKLOG/REMAINING), when completing tasks that need cross-session progress tracking, or when user mentions handoff/continue/resume/where-did-we-leave-off
---

# Session Handoff Protocol

## Overview

A protocol for preserving project context across sessions. Place PLAN (specification), WORKLOG (history), REMAINING (open work), and LESSONS (lessons learned) under `docs/` so a fresh session can restore full context instantly.

**Core principles:**
1. **AI handoff efficiency first** — the metric is "context-recovery cost reduction," not "structural beauty"
2. **Docs are always current** — update the moment a task completes
3. **Track changes** — plan changes require a changelog entry
4. **3-tier lookup is mandatory** — for long markdown: INDEX → anchor → body. **Never load a full body file.**
5. **Letter = Spirit** — violating the letter of the rule means violating its spirit too

## When to Use

- **Use**: at session start; after code writes/edits/feature work completes; on explicit user call (`/session-handoff`)
- **Don't use**: one-off questions, read-only exploration/lookup, when the user explicitly says "don't record this"

## Quick Reference

| Document | Role | Update trigger |
|---|---|---|
| `PLAN.md` | Project plan | When the plan changes |
| `WORKLOG.md` or `WORKLOG/INDEX.md` | Entry point to work history | On task completion |
| `WORKLOG/<topic>.md` (directory mode) | Per-topic detail | On task completion |
| `REMAINING.md` | Open tasks | On task complete/add/change |
| `LESSONS.md` | Mistakes & lessons | When a mistake occurs (never delete entries) |

## Doc storage location

The `docs/` directory (NOT inside `.claude/` — that's a protected area).

- **Single-file mode (small projects)**: `docs/{PLAN, WORKLOG, REMAINING, LESSONS}.md`
- **Topic-directory mode (large projects, recommended)**:
  ```
  docs/
  ├── {PLAN, REMAINING, LESSONS}.md
  ├── WORKLOG/{INDEX.md, <topic>.md, ...}
  └── specs/<feature>.md
  ```

Switching modes requires explicit user command. Procedure: [migration.md](migration.md).

---

## Mode detection (mandatory)

```
docs/WORKLOG/ exists   → topic-directory mode
        absent          → docs/WORKLOG.md exists → single-file mode
                                          absent → new project (initialize)
```

## On session start

### When existing docs are present

**Files to read (strict order)**:
1. `docs/PLAN.md`
2. `docs/REMAINING.md`
3. `docs/LESSONS.md` (if present)
4. **WORKLOG**:
   - Directory mode: `WORKLOG/INDEX.md` only. **Do not read topic-file bodies.**
   - Single-file mode: `WORKLOG.md` as-is

**Report**: current state / latest 1–3 entries / open work / lessons (repeated 2+ times shown in **bold**).

Close with: "Resuming work from the previous session. Please confirm the open items."

### New project
1. Create `docs/`
2. Ask the user to clarify the plan
3. Initialize PLAN / WORKLOG / REMAINING / LESSONS using [templates.md](templates.md)

---

## On task completion (no skipping)

The instant a task completes, **before any next work**:

1. **Record in WORKLOG**
   - Single-file: append a dated entry in `WORKLOG.md`
   - Directory mode: append in the appropriate topic file (use `misc.md` if unclear) + HTML-comment frontmatter + `{#anchor}` + **also add one line to `WORKLOG/INDEX.md` simultaneously** (omission = stale)
2. Update `REMAINING.md` (anchor link recommended)
3. If `PLAN` changed: add a row to its changelog table + record in WORKLOG too
4. If a mistake occurred: record in LESSONS or bump its count

**Self-verification (mandatory, before any next work)**:
- Directory mode: `grep "$(date +%Y-%m-%d)" docs/WORKLOG/INDEX.md` → no result means **INDEX simultaneous-update was skipped**. Fix immediately.
- After updating REMAINING: grep again to confirm the just-completed item is no longer in `[ ]` state
- After plan changes: confirm the last row of the changelog table has today's date

---

## Per-document rules

### PLAN.md
Format: [templates.md](templates.md). On plan changes: add a changelog row + a WORKLOG entry + maintain anchor links both directions.

### WORKLOG (single-file)
Reverse chronological by date. Format: [templates.md](templates.md).

### WORKLOG (topic directory)

**INDEX.md** — one line per entry, grouped chronologically. Archive old quarters via `<details>` or `INDEX-archive/<quarter>.md`:
```markdown
## YYYY-MM
- YYYY-MM-DD [topic] one-line summary → [topic.md#anchor](topic.md#anchor)
```

**Topic files** — frontmatter is **mandatory HTML comment** (invisible in markdown render + grep-friendly. YAML breaks both rendering and grep at the same time):
```markdown
<!--
date: YYYY-MM-DD
topic: <topic-slug>
tags: [tag1, tag2]
files: [path1]
session: N
-->

## YYYY-MM-DD One-line title #tag1 #tag2 {#YYYY-MM-DD-slug}

### Completed tasks
- [x] Task name
  - Detail / file / notes
```

**Field whitelist** (only these 5): `date`/`topic`/`tags`/`files`/`session`. **Do not add ad-hoc fields** (`plan_refs`, `related`, etc.) — they break grep, automation, and consistency.

**Minimum enforced**: `date` + `topic` + one-line summary + anchor. The rest (tags/files/session) may be omitted.

### REMAINING.md
Open tasks. Format: [templates.md](templates.md). Attach WORKLOG anchor links to entries when possible.

### LESSONS.md
First occurrence: one line. Second occurrence and beyond: detail + count. Merge similar items. **Never delete entries.**

---

## AI reference rule (long markdown)

When referencing long markdown, follow this order strictly:

1. **Read `WORKLOG/INDEX.md` first, alone**
2. Find the topic/tag/date in INDEX → scan only the topic file's frontmatter + `##` headers
3. Read body **only when truly necessary**
4. **Never load a full body file**

PLAN ↔ WORKLOG ↔ REMAINING: jump by anchor links. Reading other files in full is forbidden. Tag search via grep: `#auth`, `#migration`, etc.

> **Letter = Spirit:** rationalizations like "it's short this time" / "just once" / "reading the whole file is fine" violate the spirit.

---

## Red Flags — STOP if you see these (block rationalization)

> This section catches **thoughts/words right before you act**. "Common Mistakes" (below) catches symptoms after the fact.

| Rationalization | Truth |
|---|---|
| "This topic file is short, let me load the whole thing" | Length is irrelevant; rule always applies. Start from INDEX. |
| "I'll update INDEX in the next step" | "Next" = "never." Simultaneous update is enforced. |
| "Topic is ambiguous, I'll just log to INDEX" | Topic file required. If ambiguous, use `misc.md`. |
| "YAML frontmatter is more familiar" | HTML comments are enforced. YAML breaks rendering and grep at once. |
| "Adding a field like plan_refs is clearer here" | Whitelist is 5 fields. No additions. Automation/consistency break. |
| "This mistake is too minor for LESSONS" | Future-you decides what counts as minor. |
| "Skipping PLAN changelog this once is fine" | Tracking dies. Always record. |
| "I follow the spirit, so the letter is flexible" | Violating the letter = violating the spirit. |

**Same conclusion each time: apply the rule verbatim. No exceptions.**

---

## Common Mistakes (post-hoc symptoms)

> This section catches **what already went wrong**. "Red Flags" (above) catches the rationalization before action. Same rules, different capture point.

- Forgot to remove completed items in REMAINING → next session duplicates the work
- Missing file list in WORKLOG → cannot determine scope of changes
- **In directory mode, skipped simultaneous INDEX update** → INDEX goes stale, search fails
- Plan changed but changelog not updated → reasons untrackable
- Postponed recording after task completion and moved on → handoff failure
- Mistake occurred but no LESSONS entry → same mistake recurs
- AI ignores INDEX and loads topic files in full → search efficiency negated
- Wrote frontmatter as YAML → markdown rendering breaks

---

## Appendix

- **Good vs. bad entries side-by-side**: [examples.md](examples.md) — 4 Before/After pairs (topic file · REMAINING · PLAN changelog · self-verification)
- **Regression baseline**: [tests/tdd-record.md](tests/tdd-record.md) — session 6 RED 4/7 → GREEN 7/7 + 1 REFACTOR. Re-run the same scenario when rules change.
- **Empty templates**: [templates.md](templates.md) — initial PLAN/WORKLOG/REMAINING/LESSONS shells
- **v0 → topic-directory migration**: [migration.md](migration.md) — no auto-trigger; explicit user command only

---

<!-- Changelog
v6 (2026-04-25): Redesign based on writing-skills review — topic-directory mode, mandatory INDEX, frontmatter whitelist
v6.1 (2026-04-25): writing-skills re-review — SKILL.md rename, drop version label from title, add English triggers, drop section numbers, add self-verification command
v6.2 (2026-04-25): P3 split — examples.md (4 Before/After pairs) + tests/tdd-record.md (RED-GREEN baseline) added, consolidated under Appendix
v6.3 (2026-04-25): Common Mistakes / Red Flags subheading clarification — "block rationalization" vs "post-hoc symptoms"
v6.4-en (2026-05-20): English translation for public distribution; Korean preserved as SKILL.ko.md
-->
