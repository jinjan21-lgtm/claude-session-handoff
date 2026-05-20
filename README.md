# claude-session-handoff

A Claude Code skill that lets a fresh session pick up where the previous one left off, in seconds, without re-reading the chat history.

Claude Code sessions are stateless. When you close one and open another, the model forgets every decision, every open thread, every mistake you taught it not to repeat. This skill solves that by writing the project's state to disk — `PLAN`, `WORKLOG`, `REMAINING`, `LESSONS` — and teaching the model exactly when to read it, what to update, and how to verify it didn't cheat.

## What it does

On **session start**, the model reads `docs/PLAN.md`, `docs/REMAINING.md`, `docs/LESSONS.md`, and the WORKLOG index (not the bodies), then reports current state, latest entries, open work, and recurring mistakes.

On **task completion**, the model writes a WORKLOG entry, updates REMAINING, records plan changes in a changelog table, logs mistakes to LESSONS — and runs a grep to verify the update actually landed.

## Install

In Claude Code:

```
/plugin install jinjan21-lgtm/claude-session-handoff
```

That clones this repo and registers the skill. Invoke it by name:

```
/session-handoff
```

The skill also auto-activates when you say things like "continue from last session," "where did we leave off," or "이어서 작업하자."

## How it works

Three things make this skill different from a `NOTES.md` convention:

**1. Three-tier lookup, enforced.** Long markdown files are referenced by `INDEX → anchor → body`, never loaded whole. This is the difference between a context that survives a 200-entry WORKLOG and one that exhausts itself reading metadata.

**2. HTML-comment frontmatter, not YAML.** YAML fences break grep at the `---` boundary and confuse markdown renderers. HTML comments are invisible when rendered and grep cleanly. Five allowed fields, no ad-hoc extensions — the model is told why and shown what breaks if it adds `plan_refs` "just this once."

**3. Self-verification after every update.** After updating WORKLOG, the model runs `grep "$(date +%Y-%m-%d)" docs/WORKLOG/INDEX.md`. No result means it forgot to update the index. Mistakes don't survive into the next session.

## File layout the skill creates

```
docs/
├── PLAN.md           # goals, architecture, changelog table
├── REMAINING.md      # open tasks with priority + anchor links to WORKLOG
├── LESSONS.md        # mistakes, with occurrence counts
└── WORKLOG/
    ├── INDEX.md      # one line per entry, with anchor links
    ├── auth.md       # topic file: HTML-comment frontmatter + dated entries
    ├── db-migration.md
    └── tests/        # optional spec/scenario directory
```

Small projects can run in single-file mode (`docs/WORKLOG.md`) and upgrade later via the included migration procedure.

## Why this exists

The skill is at v6.3 because the earlier versions broke in predictable ways: the model would skip the INDEX update "just once," invent new frontmatter fields when classification was ambiguous, or quietly drop the changelog. Each version added a Red Flag entry — a rationalization the model needs to recognize and refuse.

The current rule set is backed by a TDD record ([`tests/tdd-record.md`](skills/session-handoff/tests/tdd-record.md)): a subagent without the skill scored 4/7 on a pressure scenario; the same subagent with the skill scored 7/7. Re-run the same scenario when changing rules.

## Korean version

This skill was originally written in Korean. The Korean source files are preserved alongside the English ones:

- [SKILL.ko.md](skills/session-handoff/SKILL.ko.md)
- [templates.ko.md](skills/session-handoff/templates.ko.md)
- [examples.ko.md](skills/session-handoff/examples.ko.md)
- [migration.ko.md](skills/session-handoff/migration.ko.md)
- [tests/tdd-record.ko.md](skills/session-handoff/tests/tdd-record.ko.md)

The English `SKILL.md` is a faithful translation; rules and field whitelists are identical.

## Compatibility

- Claude Code (CLI, desktop, web, IDE extensions)
- Tested on Windows, macOS, Linux
- No external dependencies — the skill is pure markdown rules

## License

MIT — see [LICENSE](LICENSE).
