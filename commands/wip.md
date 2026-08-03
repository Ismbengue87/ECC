# /wip — Save Work In Progress

Save current session's Work In Progress to `~/.claude/sessions/wip-latest.md`.

Run this:
1. Before ending a session (manually)
2. When about to hit context limit
3. After completing a significant task
4. When `optima-post-action` runs (automatic)

## Instructions

Write a WIP summary covering what was being worked on, what was done, and what remains.
Then save it to `~/.claude/sessions/wip-latest.md` using the Bash tool.

```bash
cat > ~/.claude/sessions/wip-latest.md << 'WIPEOF'
## WIP — {YYYY-MM-DD HH:MM}

### Project
{project name and context — e.g., "OPTIMA+ / Pipeline International"}

### Task
{description of the current task — 1-2 sentences}

### Completed this session
- {bullet: what was done}
- {bullet: files modified, decisions made, bugs fixed}

### Pending
1. {specific actionable task}
2. {specific actionable task}
3. {if any}

### Next step
{Single clear action to take at next session start}

### Key context
{Any critical context needed to resume without re-investigation: file paths, commit hashes, VPS state, errors encountered}
WIPEOF
```

Replace all `{...}` placeholders with real content before running. Do NOT use placeholder text.

After saving, confirm with: "✅ WIP saved to ~/.claude/sessions/wip-latest.md"
