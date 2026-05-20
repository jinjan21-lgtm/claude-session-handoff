# Examples — good vs. bad entries

> Concrete applications of SKILL.md rules. Before (violation) ↔ After (compliant).

---

## Example 1: WORKLOG topic-file entry

### Before — YAML frontmatter, missing anchor, missed INDEX update, ad-hoc fields

`docs/WORKLOG/auth.md`:

```markdown
---
date: 2026-04-25
topic: auth
plan_refs: [feat-login, feat-oauth]
related: feat-mobile
---

## 2026-04-25 OAuth implementation
- [x] Configure callback URL
```

Violations:
- YAML `---` frontmatter — markdown renderer may try to interpret it as metadata; `grep "^date:"` gets stopped by the `---` boundary
- `plan_refs` / `related` — fields outside the whitelist (date/topic/tags/files/session)
- No `{#anchor}` on the header — INDEX cannot jump here
- No inline `#tag` — grep search misses
- Missing simultaneous INDEX.md update

### After

`docs/WORKLOG/auth.md`:

```markdown
<!--
date: 2026-04-25
topic: auth
tags: [oauth, login]
files: [src/auth/oauth.ts]
session: 12
-->

## 2026-04-25 Configure OAuth callback URL #oauth #login {#2026-04-25-oauth}

### Completed tasks
- [x] Configure callback URL
  - Files: src/auth/oauth.ts
```

`docs/WORKLOG/INDEX.md` (added simultaneously):

```markdown
## 2026-04
- 2026-04-25 [auth] Configure OAuth callback URL → [auth.md#2026-04-25-oauth](auth.md#2026-04-25-oauth)
```

---

## Example 2: REMAINING entry

### Before — completed item still listed, no anchor link

```markdown
## High (this week)
- [x] Configure OAuth callback URL
- [ ] Add login form validation
```

Violations:
- Completed `[x]` item still in REMAINING → next session duplicates work
- New item missing WORKLOG anchor link → cannot trace where it was discussed

### After

```markdown
## High (this week)
- [ ] Add login form validation ([WORKLOG](WORKLOG/auth.md#2026-04-25-oauth))
```

Remove completed items immediately. Attach related WORKLOG anchors to new items.

---

## Example 3: PLAN changelog

### Before — goal added, changelog not updated

`PLAN.md`:

```markdown
## Goals
- [x] Basic login
- [ ] OAuth support   ← newly added

## Changelog
| Date | Change | Reason |
|------|--------|--------|
| 2026-04-01 | Initial draft | - |
```

Violation: a goal was added but the changelog is unchanged → reason and timing become untraceable.

### After

```markdown
## Changelog
| Date | Change | Reason |
|------|--------|--------|
| 2026-04-01 | Initial draft | - |
| 2026-04-25 | Added OAuth support to goals | External partner request (Slack #product) |
```

Mirror the same change in WORKLOG — bidirectional traceability.

---

## Example 4: Self-verification (immediately after task completion)

### Before — assume updates landed and move on

```bash
# WORKLOG updated → straight to the next task
```

Violation: if the simultaneous INDEX update was missed, you won't notice. The next session reads a stale INDEX.

### After

```bash
# Immediately after updating
grep "$(date +%Y-%m-%d)" docs/WORKLOG/INDEX.md
# → no result means INDEX was missed. Fix immediately.
```

Run the self-verification command after every task completion — mistakes don't survive into the next session.
