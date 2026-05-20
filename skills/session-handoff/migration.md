# v0 (single file) → v6 (topic directory) migration

Triggered only when the user explicitly says "split" or "apply v6." **No automatic trigger.**

## Procedure

1. **Backup**: copy `docs/` to `docs/_backup-<YYYY-MM-DD>/`
2. **Proposal**: present a topic-mapping plan for the current WORKLOG entries. Topic granularity = feature or area (e.g., `auth`, `mcp-config`, `migration`)
3. **One-shot user approval**
4. **AI batch conversion**:
   - `WORKLOG.md` → `WORKLOG/INDEX.md` + topic files
   - Add HTML-comment frontmatter, inline tags, and `{#anchor}` to every entry
   - Rewrite WORKLOG references in PLAN/REMAINING as anchor links
5. **Done.** No rollback, no self-check. On problems, restore via git or the backup directory.

## Topic-mapping guide

- Keep topics few (even large projects: ≤ 5–10 recommended)
- Group work in the same area under one topic
- If classification is unclear: drop into `misc.md` first; reclassify later
- Topic names: short kebab-case (`auth`, `db-migration`)

## Post-conversion checks

- Are all entries present in INDEX?
- Do anchor IDs match the headers in topic files?
- Have the text references in PLAN/REMAINING been rewritten as anchor links?

## Downgrade (v6 → v0)

Essentially never happens. If needed, the user manually merges `WORKLOG/*.md` chronologically into a single `WORKLOG.md`. No automation provided.
