# Claude Code Memory System

A persistent, file-based memory system for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that lets Claude remember context across conversations.

Claude Code is stateless by default -- each conversation starts fresh. This repo gives Claude a structured way to save and recall information between sessions: who you are, how you like to work, project context, and where to find things.

## Why

Without memory, you repeat yourself every session:
- "I'm a backend engineer, not frontend"
- "Don't mock the database in tests"
- "The deploy pipeline is in Linear project X"
- "Use snake_case in this repo"

With memory, Claude learns once and applies it going forward.

## How It Works

1. **CLAUDE.md rules** tell Claude to use a memory directory
2. Claude writes small `.md` files (one per topic) with structured frontmatter
3. **MEMORY.md** is an index of all memory files -- loaded every session
4. Claude reads relevant memories when they apply to the current task

```
~/.claude/
  CLAUDE.md              # or project-level CLAUDE.md -- references the memory rules
  rules/
    memory.md            # memory system instructions (Claude reads this every session)
  projects/
    <project-hash>/
      memory/
        MEMORY.md        # index file (always loaded)
        user_role.md     # example: who you are
        feedback_tests.md # example: testing preferences
        project_auth.md  # example: ongoing project context
        ...
```

## Setup

### 1. Copy the memory rules file

```bash
# Create the rules directory if it doesn't exist
mkdir -p ~/.claude/rules

# Copy the memory rules
cp rules/memory.md ~/.claude/rules/memory.md
```

This file contains the instructions that teach Claude how and when to save/recall memories. Claude reads all files in `~/.claude/rules/` automatically every session.

### 2. Create your memory directory

Claude Code organizes project memory under `~/.claude/projects/<project-hash>/memory/`. The easiest way to set it up:

```bash
# Start a Claude Code session in your project directory, then tell Claude:
# "Remember that I'm a [your role] working on [your project]"
# Claude will create the directory structure automatically.
```

Or create it manually:

```bash
# Find your project hash (Claude Code creates this on first use)
ls ~/.claude/projects/

# Create the memory directory
mkdir -p ~/.claude/projects/<your-project-hash>/memory

# Create the index file
echo "# Claude Code Memory" > ~/.claude/projects/<your-project-hash>/memory/MEMORY.md
```

### 3. Seed it (optional)

Copy and customize the example memories to jumpstart your setup:

```bash
cp examples/*.md ~/.claude/projects/<your-project-hash>/memory/
```

Then edit them to match your actual context.

## Memory Types

There are four types of memory, each for a different purpose:

| Type | What it stores | When to save | Example |
|------|---------------|--------------|---------|
| **user** | Your role, preferences, expertise | When Claude learns about you | "Senior Go engineer, new to React" |
| **feedback** | Corrections and confirmed approaches | When you correct Claude or validate a choice | "Don't mock DB in integration tests" |
| **project** | Ongoing work, goals, decisions | When you share project context not in code | "Auth rewrite driven by compliance, not tech debt" |
| **reference** | Pointers to external resources | When you mention where info lives | "Pipeline bugs tracked in Linear project INGEST" |

## Memory File Format

Each memory is a standalone `.md` file with YAML frontmatter:

```markdown
---
name: descriptive-name
description: one-line summary (used to decide relevance in future sessions)
type: user|feedback|project|reference
---

The actual memory content goes here.

For feedback and project types, structure as:
**Why:** the reason behind this
**How to apply:** when/where this guidance kicks in
```

## What NOT to Save

The memory system is for things Claude **can't derive** from looking at your code:

- Code patterns, architecture, file paths -- Claude can read the code
- Git history, recent changes -- `git log` is authoritative
- Debugging solutions -- the fix is in the code, the commit message has context
- Anything in CLAUDE.md files already
- Temporary task details for the current session

If something is observable from the codebase, don't duplicate it in memory.

## Tips

- **Ask Claude to remember things**: "Remember that I prefer single bundled PRs for refactors" -- Claude will save it immediately
- **Ask Claude to forget things**: "Forget the auth project memory, that's done" -- Claude will remove it
- **Keep it lean**: A few high-quality memories beat dozens of stale ones
- **Review periodically**: Memories can go stale. Ask Claude to audit its memory if things feel off
- **Be specific in descriptions**: The `description` field is how Claude decides relevance -- vague descriptions get ignored

## Examples

See the [`examples/`](examples/) directory for starter memory files you can customize:

- `user_role.md` -- your role and expertise
- `feedback_style.md` -- communication preferences
- `project_current.md` -- active project context
- `reference_tools.md` -- where to find things

## How Claude Uses Memory

- **MEMORY.md** is loaded into every conversation automatically (first 200 lines)
- Claude reads specific memory files when they seem relevant to the task
- Before acting on a memory, Claude verifies it's still current (files may have changed)
- Claude updates or removes memories that become stale

## License

MIT
