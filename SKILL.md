---
name: linear-sync
description: Synchronize git changes with Linear issues for any workspace. Use when the user runs /linear-sync, asks to "update Linear," "sync to Linear," or "update tickets," or wants to sync code changes to Linear after completing work. Also activate proactively when completed work should be reflected in Linear, such as after a coding session with multiple commits.
---

# Linear Sync

Synchronize recent git activity (commits and uncommitted changes) with Linear issues. This skill reads code changes, matches them to existing Linear issues, updates issue statuses, and identifies untracked work that needs new issues.

Works with any Linear workspace — no configuration required.

## Prerequisites

- A Linear MCP server must be connected to Claude Code (e.g., `@anthropic/linear-mcp`, `linear-server`, or similar)
- The current directory must be a git repository
- The Linear MCP server must have access to your workspace

## Workflow

Execute these steps in order:

### Step 0: Discover Workspace Context

Before syncing, dynamically discover the workspace structure using Linear MCP tools. This replaces any need for hardcoded workspace knowledge.

1. **Discover teams** — Use the Linear `list_teams` tool to fetch all teams. Record each team's name, key (issue prefix), and ID. These are used for routing issues and understanding prefixes (e.g., `ENG-`, `PD-`, `FE-`).

2. **Discover statuses per team** — For each relevant team (if many teams exist, focus on those matching the codebase or the `defaultTeam` from config), use the Linear `list_issue_statuses` tool (passing the team name or ID) to discover available workflow states and their types. Group statuses by type:
   - `backlog` — unstarted, low priority
   - `unstarted` — not yet begun
   - `started` — actively being worked on
   - `completed` — finished
   - `canceled` — abandoned

   This determines which statuses represent forward progression for Step 4.

3. **Discover projects** — Use the Linear `list_projects` tool to fetch active projects. Record project names and IDs. These are used to match code changes to project areas.

4. **Discover labels** — Use the Linear `list_issue_labels` tool to fetch available labels. Categorize them by group (if label groups exist) or by name patterns (e.g., "Bug", "Feature", priority levels).

5. **Check for config file** — Look for an optional configuration file at `.claude/linear-sync.json` (project-level) or `~/.claude/linear-sync.json` (global). Project-level takes precedence. If found, read it and apply overrides. See the Configuration section below for schema details. If no config exists, proceed with full dynamic discovery — no config is needed.

6. **Build a workspace summary** — Compile the discovered information into a mental model:
   ```
   Workspace: <organization name>
   Teams: <team1> (<KEY1>-), <team2> (<KEY2>-), ...
   Projects: <project1>, <project2>, ...
   Status flow per team: <backlog> → <unstarted> → <started> → <completed>
   Labels: <type labels>, <priority labels>, <category labels>
   ```
   This context is used throughout the remaining steps.

### Step 1: Gather Git Changes

Run these bash commands to collect recent activity:

```bash
# Recent commits with file stats (configurable depth, default 20)
git log --stat --no-merges -20

# Current branch and uncommitted changes
git branch --show-current
git status
git diff --stat
git diff --cached --stat
```

If a config file specifies `commitDepth`, use that value instead of 20.

### Step 2: Analyze Changes

For each commit and uncommitted change, extract:
1. **What changed** — files modified, features added, bugs fixed
2. **Issue references** — look for patterns matching discovered team prefixes (e.g., `ENG-123`, `PD-456`) or `#123` in commit messages and branch names
3. **Change category** — classify as: bugfix, feature, improvement, refactor, docs, or chore
4. **Scope** — use file paths and directory structure to classify the area of the codebase affected. If a config file has `projectMappings`, use those to assist. Otherwise, infer from directory names and file organization (e.g., `src/api/` → API layer, `src/auth/` → authentication).

If a config file specifies `ignorePatterns`, skip files matching those patterns.

### Step 3: Match to Existing Linear Issues

Use Linear MCP tools to find matching issues:

1. **Direct references**: If commits mention an issue identifier matching a discovered team prefix (e.g., `ENG-123`), fetch that issue directly using the Linear `get_issue` tool.

2. **Branch name matching**: Check if the current branch name matches a Linear issue identifier or contains one.

3. **Keyword search**: For commits without explicit references, search Linear for related issues using the Linear `list_issues` tool:
   - Search the most relevant teams (those whose prefix appears in the repo, the `defaultTeam` from config, or all teams if only a few exist)
   - Use keywords from commit messages as the query
   - Filter to `started` status type first (in-progress issues are most likely matches)
   - If no match, broaden to `unstarted` status type

4. **Project matching**: Match changes to discovered projects based on the area of code affected.

### Step 4: Update Existing Issues

For each matched issue, determine the appropriate update using the status types discovered in Step 0:

**Status transitions (based on discovered status types, not hardcoded names):**
- Code committed + tests pass → if the team has multiple `started`-type statuses and one suggests a review/QA phase (e.g., contains "review", "QA", or "testing" in its name), prefer that; otherwise move to the first status of type `completed`
- Bug fix merged → move to the first status of type `completed`
- Work started (uncommitted changes) → move to the first status of type `started`
- Only update status if the new status represents forward progression in the workflow. The ordering is: `backlog` → `unstarted` → `started` → `completed`. Never move backward without asking.

Use the Linear `update_issue` tool to change issue status. **Add comments** summarizing the changes using the Linear `create_comment` tool:

```markdown
### Code Changes

<summary of commits and changes>

**Files changed:**
- file1.ext
- file2.ext

**Commits:**
- `abc1234` — commit message
```

**Do NOT** update issues without presenting the plan to the user first. Show a table:

```
| Issue | Current Status | Proposed Status | Action |
|-------|---------------|-----------------|--------|
| ENG-123 | In Progress | In Review | Add comment with change summary |
| PD-456 | Todo | In Progress | Update status, add comment |
```

Wait for user confirmation before making changes.

### Step 5: Identify Untracked Work

Compare the list of changes against matched issues. For any work NOT linked to a Linear issue:

1. Group related changes into logical units of work
2. Classify each by type using discovered labels (match to available type labels like Bug, Feature, Improvement, etc.)
3. Determine the appropriate team by analyzing the changes:
   - If a config file has `teamRouting`, use those path-based rules
   - Otherwise, use the nature of the change: infrastructure/backend work → the most technical team, UI/UX/product changes → a product-oriented team, etc.
   - If only one team exists, use that team
4. **Match to a project** for each issue:
   a. Use discovered projects from Step 0
   b. If a config file has `projectMappings`, apply those rules
   c. Otherwise, match by semantic similarity between the changed code area and project names
   d. If no existing project fits, propose creating a new one
   e. Mark proposed projects as `(existing)` or `(new)` in the table

Present proposed new issues to the user:

```
| # | Type | Title | Team | Project | Labels |
|---|------|-------|------|---------|--------|
| 1 | Bug | Fix stale placeholder images | Engineering | Infrastructure (existing) | Bug |
| 2 | Feature | Add carousel for results | Engineering | UI Components (existing) | Feature |
| 3 | Improvement | New caching layer | Engineering | Performance (new) | Improvement |
```

**Ask the user** which issues to create, and allow them to:
- Approve as-is
- Change the proposed project assignment
- Modify title, team, or labels before creation
- Skip specific items
- Add to an existing issue instead

If creating a new project, create it first using the Linear `create_project` tool (which requires a team name) before creating the issues.

### Step 6: Create Approved Issues

For each approved new issue, use the Linear `create_issue` tool with:
- `title` — the issue title
- `team` — the selected team name
- `description` — markdown description with context from commits
- `labels` — selected labels from the discovered label set
- `project` — the matching project name
- `state` — set based on work state using discovered statuses: use a `completed` type status if work is done, a `started` type status if in progress
- `assignee` — `"me"`

If a config file specifies `defaultLabels` for change categories, apply those as well.

Include in the description:
- Summary of what was done
- List of relevant commits (hash + message)
- Key files changed
- Any context from the diff that helps understand the change

### Step 7: Output Summary

Present a clear summary:

```
## Linear Sync Summary

### Updated Issues (X)
- ENG-123: "Issue title" — status updated, comment added
- PD-456: "Issue title" — comment added with change details

### Created Issues (Y)
- ENG-789: "New issue title" — created as Bug in <Project>
- PD-012: "New issue title" — created as Feature in <Project>

### Unmatched Changes (Z)
- <any changes user chose not to track>

### Statistics
- Commits analyzed: N
- Issues updated: X
- Issues created: Y
- Untracked changes: Z
```

## Configuration (Optional)

The skill supports an optional JSON config file for power users who want to customize behavior. No config is required — the skill works out of the box with any Linear workspace.

**Config file locations** (project-level overrides global):
- `.claude/linear-sync.json` — project-level
- `~/.claude/linear-sync.json` — global

**Supported fields** (all optional):

| Field | Type | Description |
|-------|------|-------------|
| `defaultTeam` | string | Team name to use when routing is ambiguous |
| `commitDepth` | number | Number of recent commits to analyze (default: 20) |
| `projectMappings` | object | Map file path prefixes to project names |
| `defaultLabels` | object | Map change categories to label arrays |
| `teamRouting` | object | Map path keywords to team names |
| `ignorePatterns` | array | File patterns to skip during analysis |

See `references/config-schema.md` for full documentation.

## Error Handling

- **No Linear MCP tools available**: If no Linear tools are found in the current session, inform the user that a Linear MCP server must be configured. Suggest checking their Claude Code MCP settings.
- **Linear MCP tool failure**: Inform the user and suggest retrying. Do not silently skip updates.
- **No teams found**: If `list_teams` returns empty, the MCP server may not be authorized. Ask the user to verify their Linear connection.
- **No matching issues found**: Report unmatched commits clearly in the summary; propose new issues for them.
- **Ambiguous matches**: If a commit could match multiple issues, present the options and let the user choose.
- **Empty results from search**: Broaden the search terms or check all discovered teams before concluding no match exists.
- **Config file parse error**: Warn the user about the invalid config and proceed with full dynamic discovery.

## Important Rules

1. **Always ask before modifying** — never update or create issues without user confirmation
2. **Prefer existing issues** — match to existing issues before proposing new ones
3. **Route to the right team** — use discovered teams and their typical scope to choose correctly
4. **Include context** — comments and descriptions should have enough detail to be useful standalone
5. **Respect status flow** — only move issues forward based on discovered status type ordering (backlog → unstarted → started → completed), never backward without asking
6. **One comment per sync** — don't spam issues with multiple comments; consolidate changes into one update
7. **Branch awareness** — the current branch name often contains the issue key or a description of the work
8. **No hardcoded tool names** — reference Linear MCP tools by their logical name (e.g., "the Linear `list_teams` tool") and let Claude resolve the actual function name from available tools in the session
