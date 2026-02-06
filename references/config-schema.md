# Configuration Schema

The `linear-sync` skill supports an optional JSON configuration file for customizing behavior. No configuration is required — the skill works out of the box with any Linear workspace through dynamic discovery.

## File Locations

| Location | Scope |
|----------|-------|
| `.claude/linear-sync.json` | Project-level (takes precedence) |
| `~/.claude/linear-sync.json` | Global (fallback) |

If both exist, the project-level file takes precedence.

## Fields

### `defaultTeam`
- **Type:** `string`
- **Default:** none (auto-detected)
- **Description:** Team name to use when routing is ambiguous. If your workspace has multiple teams and changes don't clearly belong to one, this team is used as the fallback.

### `commitDepth`
- **Type:** `number`
- **Default:** `20`
- **Description:** Number of recent commits to analyze during sync. Increase for long sessions; decrease for quick syncs.

### `projectMappings`
- **Type:** `object` (keys: path prefixes, values: project names)
- **Description:** Map file path prefixes to Linear project names. When changes affect files under a mapped path, they are assigned to that project. Paths are matched as prefixes against the repository root.

```json
{
  "projectMappings": {
    "src/api/": "API Layer",
    "src/auth/": "Authentication",
    "src/components/": "Frontend",
    "infra/": "Infrastructure"
  }
}
```

### `defaultLabels`
- **Type:** `object` (keys: change categories, values: label name arrays)
- **Description:** Map change categories (as determined during analysis) to default labels. Categories are: `bugfix`, `feature`, `improvement`, `refactor`, `docs`, `chore`.

```json
{
  "defaultLabels": {
    "bugfix": ["Bug"],
    "feature": ["Feature"],
    "improvement": ["Improvement"],
    "refactor": ["Technical Debt"]
  }
}
```

### `teamRouting`
- **Type:** `object` (keys: path keywords, values: team names)
- **Description:** Route changes to specific teams based on keywords found in file paths. Keywords are matched as substrings.

```json
{
  "teamRouting": {
    "backend": "Engineering",
    "frontend": "Frontend",
    "design": "Design",
    "infra": "Platform"
  }
}
```

### `ignorePatterns`
- **Type:** `string[]`
- **Description:** File patterns to skip during change analysis. Useful for excluding generated files, lock files, or CI configuration.

```json
{
  "ignorePatterns": [
    "package-lock.json",
    "yarn.lock",
    ".github/",
    "*.generated.ts",
    "dist/"
  ]
}
```

## Full Example

```json
{
  "defaultTeam": "Engineering",
  "commitDepth": 30,
  "projectMappings": {
    "src/api/": "API Layer",
    "src/auth/": "Authentication",
    "src/components/": "Frontend Components",
    "tests/": "Testing Infrastructure"
  },
  "defaultLabels": {
    "bugfix": ["Bug"],
    "feature": ["Feature"],
    "improvement": ["Improvement"]
  },
  "teamRouting": {
    "backend": "Engineering",
    "frontend": "Frontend",
    "design": "Design"
  },
  "ignorePatterns": [
    "package-lock.json",
    "yarn.lock",
    ".github/",
    "dist/"
  ]
}
```
