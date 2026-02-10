# Ralph Loop Template

An autonomous AI agent loop pattern for Claude Code. Ralph spawns fresh Claude Code sessions in a loop, each picking up the next incomplete user story from a PRD, implementing it, committing, and advancing.

## Quick Start

1. **Copy this template into your project root:**
   ```bash
   cp -r ralph_init/* /path/to/your/project/
   cp -r ralph_init/.claude /path/to/your/project/
   cp -r ralph_init/.omc /path/to/your/project/
   ```

2. **Create your PRD:**
   ```bash
   cp prd.json.example prd.json
   ```
   Edit `prd.json` with your project name, branch name, and user stories. Each story needs:
   - `id`: Unique identifier (e.g., "US-001")
   - `title`: Short description
   - `description`: What to implement
   - `acceptanceCriteria`: List of testable criteria
   - `priority`: Execution order (1 = first)
   - `passes`: Set to `false` (ralph sets to `true` when done)

3. **Run ralph:**
   ```bash
   ./ralph.sh 10          # Run up to 10 iterations
   ./ralph.sh --no-cutoff  # Disable time-based cutoff
   ./ralph.sh --force 20   # Skip usage warnings, 20 iterations
   ```

## How It Works

```
ralph.sh loop:
  1. Check if all stories complete → exit if done
  2. Spawn Claude Code with CLAUDE.dev.md instructions
  3. Claude reads prd.json, picks highest-priority incomplete story
  4. Claude implements the story, runs checks, commits
  5. Claude updates prd.json (passes: true) and progress.txt
  6. PostToolUse hook detects story completion → kills session early
  7. ralph.sh auto-commits bookkeeping, advances to next iteration
```

## Files

| File | Purpose |
|------|---------|
| `ralph.sh` | Main loop script |
| `CLAUDE.dev.md` | Agent instructions (fed to Claude each iteration) |
| `prd.json` | Your product requirements (user stories) |
| `progress.txt` | Append-only log of what each iteration accomplished |
| `.claude/hooks/ralph-story-done.sh` | PostToolUse hook for early termination |
| `.claude/settings.local.json` | Claude Code settings with hook config |
| `.omc/state/ralph-config.json` | Token limit and warning threshold config |

## Features

- **Early termination**: Hook detects when a story is marked complete and kills the Claude session immediately, saving tokens
- **Rate limit retry**: Detects rate limit messages, parses reset time, sleeps, and retries (up to 3 attempts)
- **Time-based cutoff**: Stops the loop after a configurable hour (default 4 AM) to save quota
- **Weekly usage warning**: Reads `~/.claude/stats-cache.json` and warns when approaching token limits
- **Branch archiving**: Archives previous PRD/progress when switching branches
- **Incremental progress**: Each iteration appends learnings to `progress.txt` so future iterations benefit

## Configuration

Edit `.omc/state/ralph-config.json`:
```json
{
  "weeklyTokenLimit": 500000,
  "warningThreshold": 0.8
}
```

- `weeklyTokenLimit`: Your plan's weekly token budget (Pro: ~500K, Max: ~2M)
- `warningThreshold`: Warn at this percentage of limit (0.8 = 80%)

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)
- `jq` installed (`brew install jq`)
- `python3` available (for time calculations and usage tracking)

## Tips

- **Story sizing**: Each story should be completable in one Claude Code session (1-3 files, clear scope)
- **Priority ordering**: Set priorities to respect dependencies (lower number = implemented first)
- **Acceptance criteria**: Be specific and testable — ralph uses these to verify completion
- **Progress log**: Read `progress.txt` after a run to see what happened and what was learned
- **Iteration count**: Use `story_count + 3` as max iterations for retry headroom
