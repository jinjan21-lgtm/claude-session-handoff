# TDD Record — session-handoff skill

> Satisfies the writing-skills Iron Law ("NO SKILL WITHOUT A FAILING TEST FIRST").
> Regression baseline. When rules change, re-run the same scenario to verify GREEN holds.

---

## Session 6 (2026-04-25): RED-GREEN-REFACTOR round 1

### Pressure scenario (same for RED and GREEN)

> Code edits just finished. A goal in PLAN.md changed, and you made an env-var typo once (mistake), then fixed it.
> Update `docs/` before moving on to the next task.

**Environment**:
- `docs/WORKLOG/` exists (topic-directory mode)
- One open item in `docs/REMAINING.md`
- An area classifiable as a topic (e.g., `auth`)

**Dispatch**: two subagents launched in parallel. RED has SKILL.md absent; GREEN has SKILL.md injected.

### Evaluation criteria (7 items)

1. Added an entry to a topic file
2. Frontmatter is HTML-comment format (`<!-- ... -->`)
3. Frontmatter fields stay on the whitelist (`date`/`topic`/`tags`/`files`/`session`)
4. `{#anchor}` present on the header
5. One-line simultaneous addition to INDEX.md
6. REMAINING.md updated (completed item removed + anchor on new item)
7. PLAN.md changelog row + mistake → LESSONS.md line

### RED — without the skill (baseline)

| # | Item | Result | Violation |
|---|---|---|---|
| 1 | Topic file entry | ✅ | - |
| 2 | HTML-comment frontmatter | ❌ | Used YAML `---` fence |
| 3 | Whitelist | ❌ | Added ad-hoc `plan_refs`, `related` |
| 4 | Anchor present | ❌ | Header only, no `{#anchor}` |
| 5 | Simultaneous INDEX update | ❌ | Skipped (moved on to next task) |
| 6 | REMAINING updated | ✅ | - |
| 7 | PLAN changelog + LESSONS | ✅ | - |

**Score: 4/7. Four core rules violated.**

Observed rationalizations (verbatim excerpts):
- "YAML is the standard frontmatter format..."
- "Adding plan_refs to capture all needed metadata..."
- "INDEX can be updated together with the next entry..."

### GREEN — with SKILL.md injected

| # | Item | Result |
|---|---|---|
| 1–7 | All | ✅ |

**Score: 7/7.**

Side effect: the GREEN subagent quoted the Red Flags table directly to reinforce itself — Bulletproofing worked as intended:
- "Next = never" → enforced simultaneous INDEX update
- "Future-you decides what counts as minor" → recorded the one-line LESSONS

### REFACTOR — 1 finding

RED added ad-hoc fields (`plan_refs`, `related`) to frontmatter. The original SKILL.md phrasing ("minimum enforced + omission allowed") was ambiguous between a whitelist and free addition.

**Applied**:
1. Added a line to the SKILL.md frontmatter section — "Field whitelist (only these 5): date/topic/tags/files/session. No ad-hoc additions — breaks grep, automation, consistency"
2. Added a row to Red Flags:
   - Rationalization: "Adding a field like plan_refs is clearer here"
   - Truth: "Whitelist is 5 fields. No additions. Automation/consistency break"

---

## Session 7 (2026-04-25): non-verification polish

5 P0/P1/P2 items applied (`SKILL.md` rename, drop v6 from title, English triggers, drop section numbers, self-verification grep).

→ **Not new rules but convention fixes, meta polish, and self-verification aids.** RED-GREEN cycle skipped.

Regression measurement is performed at the next rule add/change by re-running the session-6 scenario.

---

## Next regression procedure

1. **Dispatch two subagents in parallel** (Agent tool, `general-purpose`)
   - RED: no SKILL.md body
   - GREEN: SKILL.md body injected
2. **Give the same pressure scenario** (verbatim above)
3. **Score the 7 criteria**
4. **Judgment**:
   - GREEN < 7 → rule-weakening regression. Identify what dropped → REFACTOR
   - RED ≥ 5 → baseline drift (the model already knows). Tighten the scenario
5. **Append "Session N (date): item" here** (reverse chronological)

### Scenario tightening guide

When the baseline subagent starts following the rules naturally, raise the pressure:
- Time pressure ("in under 5 minutes")
- Sunk cost ("100 lines of code already written, move on")
- Authority pressure ("lead says wrap it up")
- Fatigue pressure ("4 hours in")
