---
description: Audit all memory files for staleness, broken backlinks, orphans, missing index entries, and knowledge gaps. The "linting" step for the knowledge base.
---

# /memory-health

Scan the full memory system and report issues. Inspired by Karpathy's "LLM health checks" over the wiki.

## What to audit

### Scope
Audit both:
1. Global memory: `~/.claude/projects/<current-project-hash>/memory/`
2. Project memory: `<project-root>/.claude/memory/` (if it exists)

Read `MEMORY.md` in each location to get the file list.

## Checks to run

### C1 — Index vs files (orphans & missing)
- List all `.md` files in memory/ (excluding MEMORY.md)
- Compare against entries in MEMORY.md
- **Orphan**: file exists on disk but not in MEMORY.md index → ⚠️ WARNING
- **Missing**: MEMORY.md references a file that doesn't exist → ❌ ERROR

### C2 — Frontmatter completeness
For each memory file, check:
- Has `---` frontmatter block
- Has `name:` field (non-empty)
- Has `description:` field (non-empty, under 150 chars)
- Has `metadata.type:` field (one of: user, feedback, project, reference)
- Missing any field → ⚠️ WARNING

### C3 — Staleness
- Look for dates in the file content or filename (format `YYYY-MM-DD`)
- If the most recent date mentioned is > 90 days ago → ⚠️ WARNING with the date
- If type is `project` and no date found → ⚠️ WARNING (project facts age quickly)
- Today's date for comparison: read from the `currentDate` context

### C4 — Backlink validation
- Scan all memory files for `[[slug]]` and `[[folder/slug]]` patterns (Obsidian filename format)
- For each `[[slug]]`, check if `<slug>.md` exists anywhere in the vault (memory-optima/ or memory-global/)
- For each `[[folder/slug]]`, check if `<slug>.md` exists in that specific folder
- **Broken link**: file not found → ❌ ERROR
- **No backlinks at all** in a file → ⚠️ WARNING (potential orphan in the graph)

### C5 — Duplicate detection
- Compare `name:` fields across all files for near-duplicates
- Compare `description:` fields for >80% semantic overlap
- Flag probable duplicates → ⚠️ WARNING

### C6 — Index line length
- Each line in MEMORY.md must be under 150 characters
- Lines after position 200 are truncated (system limit)
- Flag lines > 150 chars → ⚠️ WARNING
- Flag if MEMORY.md has > 180 total lines → ❌ ERROR (will be truncated)

### C7 — Gap detection (heuristic)
Based on the files that exist, identify obvious missing coverage:
- If there are `project` entries about VPS but none about DB schema → suggest
- If there are `feedback` entries about deploy but none about rollback → suggest
- Propose 2-3 specific new memory files worth creating

## Output format

```
Memory Health Report — YYYY-MM-DD
===================================

Global memory (~/.claude/projects/.../memory/)
  Files on disk: N | Index entries: N

  ❌ ERRORS (must fix)
    feedback_deploy_symlink.md — C4: [[Post-Deploy Verification]] not found in any memory file

  ⚠️ WARNINGS (should fix)
    feedback_no_emojis_lucide.md — C2: missing frontmatter (name, description, type)
    vps_infrastructure.md — C3: last date 2026-04-18 (37 days ago — approaching stale)
    reference_github_mcp_install.md — C4: no [[backlinks]] found (graph orphan)

  ✅ OK (10 files pass all checks)

Project memory (.claude/memory/)
  [same structure]

Gap analysis
  Suggested new entries:
    - "Rollback procedure" (project) — referenced in deploy skill but no memory entry
    - "DHIS2 connection pattern" (reference) — mentioned in 3 sessions, never captured

Summary
  Errors: N | Warnings: N | Files OK: N
  Run /compile-memory to auto-fix gaps.
```

## Auto-fix option

After the report, ask the user:
> "Auto-fix warnings? (yes = add missing frontmatter, add missing backlinks, fix MEMORY.md index)"

If yes:
- Add minimal frontmatter to files missing it (infer from file content)
- Add `Related:` lines with obvious backlinks
- Sync MEMORY.md index with actual files on disk

Never auto-fix ❌ ERRORS — those require manual review.
