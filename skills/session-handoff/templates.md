# Document templates

Use these shells to create the `docs/` documents when starting a new project.

---

## PLAN.md

```markdown
# Project name

## Overview
Goal and background.

## Goals
- [ ] Goal 1
- [ ] Goal 2

## Tech stack
- Language / framework

## Architecture
Key structure.

## Major features
### Feature 1
- Description
- Requirements

### Feature 2
- Description
- Requirements

## Schedule / milestones
- Phase 1: ...
- Phase 2: ...

## Work history
- Entry point: [docs/WORKLOG/INDEX.md](WORKLOG/INDEX.md) (or [WORKLOG.md](WORKLOG.md))
- Topics: <links to topic files as needed>

## Changelog
| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Initial draft | - |
```

---

## WORKLOG — single-file mode (small projects)

`docs/WORKLOG.md`:

```markdown
# Work log

## YYYY-MM-DD

### Completed tasks
- [x] Task name
  - Detail: what was done
  - Files: key files modified
  - Notes: anything noteworthy

---

## Earlier dates...
```

---

## WORKLOG — topic-directory mode (large projects, recommended)

### `docs/WORKLOG/INDEX.md`

```markdown
# WORKLOG INDEX

> AI entry point. Check here before reading bodies. One line per entry + anchor link.

## YYYY-MM (active)
- YYYY-MM-DD [topic] one-line summary → [topic.md#YYYY-MM-DD](topic.md#YYYY-MM-DD)
- ...

## YYYY-MM (prior)
- ...

<details>
<summary>Earlier quarters</summary>

## YYYY-Q?
- archive/YYYY-Q?.md
</details>

---

> Topic directory:
> - [topic-1.md](topic-1.md) — one-line description
> - [topic-2.md](topic-2.md) — one-line description
```

### `docs/WORKLOG/<topic>.md`

```markdown
# WORKLOG — <topic>

> One-line topic description. Links to related spec / PLAN.

---

<!--
date: YYYY-MM-DD
topic: <topic-slug>
tags: [tag1, tag2]
files: [path1, path2]
session: N
-->

## YYYY-MM-DD One-line title #tag1 #tag2 {#YYYY-MM-DD}

### Completed tasks
- [x] Task name
  - Detail: what was done
  - Files: key files modified
  - Notes: anything noteworthy

---

(next entry, reverse chronological)
```

**Minimum enforced**: `date` + `topic` + one-line summary + anchor. The rest (tags / files / session / 4 sub-sections) may be omitted.

---

## REMAINING.md

```markdown
# Open work

> Last updated: YYYY-MM-DD

## Urgent (handle now)
- [ ] Task description (related: [WORKLOG anchor](WORKLOG/topic.md#anchor))

## High (this week)
- [ ] Task description

## Normal
- [ ] Task description

## Low (when time permits)
- [ ] Task description

## On hold (blocked)
- [ ] Task description
  - Blocker: reason
```

---

## LESSONS.md

```markdown
# Lessons learned

> First occurrence: one-line summary | Second+: detail — prevention (N times)

(no lessons recorded yet)
```
