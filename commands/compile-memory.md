---
description: Compile raw session data into structured memory files and rebuild MEMORY.md index with backlinks.
---

# /compile-memory

Read raw sources (sessions, learnings-pending, VPS lessons) → detect patterns → create/update memory files → rebuild MEMORY.md index → add backlinks.

Inspired by Karpathy's `raw/ → LLM-compiled wiki` pipeline.

## Scope detection

First, determine context:
- If working directory contains `.claude/memory/`, this is a **project compile** (update that project's memory)
- Otherwise, this is a **global compile** (update `~/.claude/projects/<hash>/memory/`)

Run both unless the user specifies one.

## Step 1 — Collect raw sources

### Session files (always)
Read all files in `~/.claude/sessions/` matching `YYYY-MM-DD.md`:
- Prioritize the last 14 days
- Also read `~/.claude/sessions/learnings-pending.md` if it exists

For each session file, extract:
- What was built or fixed
- Decisions made and why
- Errors encountered and their resolution
- Behavioral patterns from the user (corrections, confirmations)
- New tools, commands, or workflows discovered

### VPS lessons (only if OPTIMA+ project is active)
Read `/home/optimaplus/tasks/lessons.md` via `hostinger-vps` MCP if available.
Extract patterns not already captured in memory.

### Sentry / Linear (optional, if MCPs connected)
Scan last 7 days of Sentry issues for recurring patterns.
Scan Linear closed issues for workflow learnings.

## Step 2 — Map against existing memory

Read all existing memory files from `MEMORY.md` index.
For each extracted pattern:

1. Search existing memory file names and descriptions for overlap
2. **If strong overlap** (>70% conceptual match) → update that file, add new context
3. **If no overlap** → create a new memory file

## Step 3 — Create/update memory files

### For new files
Use this frontmatter template:

```markdown
---
name: <short-kebab-slug>
description: <one-line summary — specific enough to decide relevance in future sessions>
metadata:
  type: <user|feedback|project|reference>
---

<memory content>

**Why:** <reason this matters>
**How to apply:** <when to use this knowledge>

Related: [[Slug A]] | [[Slug B]]
```

### For existing files
- Append new evidence or context under existing content
- Update the `description:` if it's now more specific
- Add or extend the `Related:` backlinks line

### Memory types
- `feedback` — behavioral rule (correction or confirmation)
- `project` — fact about ongoing work, infra, decisions
- `reference` — pointer to external resource
- `user` — info about the user's role/preferences

## Step 4 — Rebuild MEMORY.md index

After all files are created/updated, rewrite the `MEMORY.md` index:

```markdown
# <Project or Global> Memory Index
<!-- <N> entries — last compiled YYYY-MM-DD -->

## Feedback (behavioral rules)
- [Name](file.md) — one-line hook

## Project (facts & decisions)
- [Name](file.md) — one-line hook

## Reference (external pointers)
- [Name](file.md) — one-line hook
```

Rules:
- Each line under 150 characters
- Group by type (feedback / project / reference / user)
- List in reverse chronological order within each group
- Remove entries for files that no longer exist

## Step 5 — Validate and report

After compilation, report:

```
Compiled: YYYY-MM-DD

Sources read:
  - N session files (YYYY-MM-DD to YYYY-MM-DD)
  - learnings-pending.md: [found/not found]
  - VPS lessons.md: [read/skipped]

Memory changes:
  - X files created
  - Y files updated
  - Z files unchanged
  - MEMORY.md index rebuilt (N entries)

Backlinks added: N new [[link]] references

Suggested next actions:
  - [any gaps noticed, e.g., "no memory for X pattern seen 3 times in sessions"]
```

## Notes

- Never delete existing memory without asking the user
- If a session file contains contradictory information, flag it instead of silently overwriting
- Prefer updating an existing file over creating a near-duplicate
- The `learnings-pending.md` file is a staging area — after compiling, ask the user if it should be cleared
- Run `/memory-health` after compile to validate the resulting state
