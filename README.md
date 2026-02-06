# linear-sync

A Claude Code skill that synchronizes git changes with Linear issues. Works with any Linear workspace out of the box — no configuration required.

## Why this exists

The Linear MCP server gives Claude Code the *ability* to read and write Linear issues. This skill gives it the *judgment* for when and how to use those abilities after a coding session.

Without this skill, keeping Linear in sync with your code means manually telling Claude what to update, which issues to find, and what new tickets to create. With it, you run `/linear-sync` and the skill handles the entire workflow: reading your git history, discovering your workspace structure, matching commits to issues, proposing updates, and creating tickets for untracked work — all with your approval before any changes are made.

**What the Linear MCP server provides:** Raw tools to create, read, and update Linear issues, projects, and labels.

**What this skill adds on top:**
- A structured workflow that reads git history and correlates it with Linear issues
- Automatic workspace discovery (teams, statuses, projects, labels) so nothing is hardcoded
- Intelligent matching of code changes to existing issues by branch name, commit references, and keyword search
- Status progression logic that respects your team's workflow (never moves issues backward)
- Detection of untracked work and proposals for new issues with correct team, project, and label assignments
- A confirmation step before any mutation — you always review the plan first

## Prerequisites

1. [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
2. A Linear MCP server connected to Claude Code (e.g., [`@anthropic/linear-mcp`](https://www.npmjs.com/package/@anthropic/linear-mcp) or similar)

## Installation

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/philgetzen/linear-sync.git ~/.claude/skills/linear-sync
```

Or, if you prefer to keep the repo elsewhere and symlink:

```bash
git clone https://github.com/philgetzen/linear-sync.git ~/Development/linear-sync
ln -s ~/Development/linear-sync ~/.claude/skills/linear-sync
```

## Usage

In any git repository with Claude Code:

```
/linear-sync
```

Or use natural language:

- "Update Linear with my recent changes"
- "Sync to Linear"
- "Update tickets"

The skill will automatically discover your workspace structure (teams, projects, labels, statuses) and walk you through the sync process.

## Configuration (Optional)

For power users who want to customize behavior, create a config file:

- `.claude/linear-sync.json` — project-level (takes precedence)
- `~/.claude/linear-sync.json` — global

```json
{
  "defaultTeam": "Engineering",
  "commitDepth": 20,
  "projectMappings": {
    "src/api/": "API Layer",
    "src/auth/": "Authentication"
  },
  "defaultLabels": {
    "bugfix": ["Bug"],
    "feature": ["Feature"]
  },
  "teamRouting": {
    "backend": "Engineering",
    "design": "Design"
  },
  "ignorePatterns": ["package-lock.json", ".github/"]
}
```

All fields are optional. See [references/config-schema.md](references/config-schema.md) for full documentation.

## How it works

1. **Discover** — Fetches your workspace structure (teams, projects, labels, statuses) via the Linear MCP server
2. **Gather** — Reads recent git commits and uncommitted changes
3. **Analyze** — Classifies changes by type, scope, and affected area
4. **Match** — Finds existing Linear issues that correspond to the changes
5. **Propose** — Shows you a plan: which issues to update, which new issues to create
6. **Execute** — After your approval, updates and creates issues with full context
7. **Report** — Outputs a summary of everything that was synced

## License

MIT
