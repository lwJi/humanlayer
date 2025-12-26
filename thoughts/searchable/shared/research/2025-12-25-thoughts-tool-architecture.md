---
date: 2025-12-25T00:00:00-08:00
researcher: liwei
git_commit: 2884ed5211dced3d1441a5182f044ca90c41117f
branch: local
repository: humanlayer
topic: "Thoughts Tool Architecture and Implementation"
tags: [research, codebase, thoughts, hlyr, typescript]
status: complete
last_updated: 2025-12-25
last_updated_by: liwei
---

# Research: Thoughts Tool Architecture and Implementation

**Date**: 2025-12-25
**Researcher**: liwei
**Git Commit**: 2884ed5211dced3d1441a5182f044ca90c41117f
**Branch**: local
**Repository**: humanlayer

## Research Question

How does the "thoughts tool" work, why does it exist, and what files and line numbers are relevant to its implementation?

## Summary

The **Thoughts Tool** is a system for managing developer notes, architecture decisions, and development thoughts **separately from code repositories** while keeping them tightly integrated with the development workflow. It solves the problem of accidentally committing private notes to code repos while making them accessible to AI coding assistants.

The system is implemented entirely in TypeScript as part of the `hlyr` CLI tool, with 9 command files providing init, sync, status, config, uninit, and profile management functionality.

## Why It Exists

The thoughts system addresses several key problems:

1. **Separation of concerns**: Keeps developer thoughts/notes in a dedicated git repository separate from code
2. **Accident prevention**: Git hooks prevent accidentally committing thoughts to code repositories
3. **AI-friendly access**: Structured directory with searchable hard links for AI tool access (since many search tools don't follow symlinks)
4. **Team collaboration**: Supports shared team notes (`shared/`) alongside personal notes (`{user}/`)
5. **Cross-project notes**: Global directory for notes that span multiple repositories

## Detailed Findings

### Core Architecture

The thoughts system uses a **symlink-based architecture** that creates the illusion of thoughts being part of a code repository while actually storing them in a separate location:

```
Code Repository                    Thoughts Repository (~/thoughts/)
your-project/                      ~/thoughts/
├── thoughts/                      ├── repos/
│   ├── alice/    ────symlink───→  │   └── your-project/
│   ├── shared/   ────symlink───→  │       ├── alice/
│   ├── global/   ────symlink───→  │       └── shared/
│   └── searchable/ (hard links)   └── global/
└── .git/hooks/                        ├── alice/
    ├── pre-commit (protection)        └── shared/
    └── post-commit (auto-sync)
```

### Implementation Files

#### Main Entry Point
- `hlyr/src/commands/thoughts.ts` - Main thoughts command entry point

#### Core Commands
| File | Purpose | Key Functions |
|------|---------|---------------|
| `hlyr/src/commands/thoughts/init.ts:319-728` | Initialize thoughts for a repository | `thoughtsInitCommand()`, `setupGitHooks()`, `generateClaudeMd()` |
| `hlyr/src/commands/thoughts/sync.ts:198-243` | Sync thoughts and create searchable directory | `thoughtsSyncCommand()`, `createSearchDirectory()`, `syncThoughts()` |
| `hlyr/src/commands/thoughts/status.ts` | Check setup status | `thoughtsStatusCommand()` |
| `hlyr/src/commands/thoughts/config.ts` | View/edit configuration | `thoughtsConfigCommand()` |
| `hlyr/src/commands/thoughts/uninit.ts` | Remove thoughts setup | `thoughtsUninitCommand()` |

#### Profile Management
- `hlyr/src/commands/thoughts/profile/create.ts` - Create new profile
- `hlyr/src/commands/thoughts/profile/list.ts` - List profiles
- `hlyr/src/commands/thoughts/profile/show.ts` - Show profile details
- `hlyr/src/commands/thoughts/profile/delete.ts` - Delete profiles

#### Configuration Management
- `hlyr/src/thoughtsConfig.ts:8-422` - Configuration types, path resolution, directory structure management

### Key Implementation Details

#### 1. Initialization Process (`init.ts:319-728`)

The init command performs these steps:

1. **Validate git repository** (lines 321-329): Ensures current directory is a git repo
2. **Load/create global configuration** (lines 332-398): First-time setup prompts for:
   - Thoughts repository location (default: `~/thoughts`)
   - Repos directory name (default: `repos`)
   - Global directory name (default: `global`)
   - Username (cannot be "global")
3. **Create repository mapping** (lines 486-600): Maps current repo to a thoughts subdirectory
4. **Create symlinks** (lines 644-660):
   - `thoughts/{user}` → `{thoughtsRepo}/repos/{repoName}/{user}`
   - `thoughts/shared` → `{thoughtsRepo}/repos/{repoName}/shared`
   - `thoughts/global` → `{thoughtsRepo}/global`
5. **Setup git hooks** (lines 689-692): Installs pre-commit and post-commit hooks
6. **Generate CLAUDE.md** (lines 680-686): Creates AI context documentation

#### 2. Git Hooks (`init.ts:188-316`)

**Pre-commit hook** (lines 219-235):
- Checks if staged files match `^thoughts/` pattern
- If match found, displays error, unstages thoughts directory, and exits with code 1
- Chains to existing pre-commit hook if present at `{hook}.old`

**Post-commit hook** (lines 238-260):
- Skips sync if in a worktree (detects `.git` as file)
- Extracts commit message via `git log -1 --pretty=%B`
- Executes `humanlayer thoughts sync` in background with commit message
- Chains to existing post-commit hook if present

**Hook versioning** (line 216): Uses `HOOK_VERSION = '3'` for update detection

#### 3. Sync Process (`sync.ts:198-243`)

The sync command:

1. **Validates configuration** (lines 201-216)
2. **Updates symlinks for new users** (lines 218-230): Adds symlinks for other team members
3. **Creates searchable directory** (lines 232-234): Calls `createSearchDirectory()`
4. **Syncs git repository** (lines 236-238): Commits, pulls with rebase, pushes

#### 4. Searchable Directory Creation (`sync.ts:101-196`)

The searchable directory solves the problem that many search tools don't follow symlinks:

1. **Cleanup** (lines 105-124): Removes old `.search` and existing `searchable` directories
2. **File discovery** (lines 130-167): Recursively finds all files following symlinks
   - Uses cycle prevention via visited set
   - Skips hidden files and `CLAUDE.md`
3. **Hard link creation** (lines 172-193):
   - Resolves symlinks to real paths via `fs.realpathSync()`
   - Creates hard links from real files to searchable directory
   - Silently skips files on different filesystems

#### 5. Configuration Structure (`thoughtsConfig.ts:8-15`)

```typescript
interface ThoughtsConfig {
  thoughtsRepo: string      // Root directory (e.g., "~/thoughts")
  reposDir: string          // Subdirectory for repos (e.g., "repos")
  globalDir: string         // Subdirectory for global (e.g., "global")
  user: string              // Username for organizing thoughts
  repoMappings: Record<string, string | RepoMappingObject>
  profiles?: Record<string, ProfileConfig>
}
```

**Config file location** (from `config.ts:232-234`):
- Default: `~/.config/humanlayer/humanlayer.json`
- Or `$XDG_CONFIG_HOME/humanlayer/humanlayer.json`

#### 6. Profile System (`thoughtsConfig.ts:178-222`)

Profiles allow different thoughts storage locations:

```typescript
// Simple mapping (legacy)
repoMappings["/path/to/repo"] = "repo_name"

// Profile-based mapping
repoMappings["/path/to/repo"] = {
  repo: "repo_name",
  profile: "work"
}
```

Resolution via `resolveProfileForRepo()` (lines 178-222):
- String mapping → default configuration
- Object mapping with valid profile → profile configuration
- Object mapping without profile → default configuration

## Code References

### Core Implementation
- `hlyr/src/commands/thoughts/init.ts:319` - Main init command entry point
- `hlyr/src/commands/thoughts/init.ts:188-316` - Git hooks setup
- `hlyr/src/commands/thoughts/init.ts:644-660` - Symlink creation
- `hlyr/src/commands/thoughts/sync.ts:198-243` - Main sync command
- `hlyr/src/commands/thoughts/sync.ts:101-196` - Searchable directory creation
- `hlyr/src/commands/thoughts/sync.ts:32-99` - Git synchronization
- `hlyr/src/thoughtsConfig.ts:8-22` - Configuration interfaces
- `hlyr/src/thoughtsConfig.ts:42-47` - Path expansion (`expandPath()`)
- `hlyr/src/thoughtsConfig.ts:130-162` - Path construction functions
- `hlyr/src/thoughtsConfig.ts:178-222` - Profile resolution
- `hlyr/src/thoughtsConfig.ts:261-345` - Directory structure creation
- `hlyr/src/thoughtsConfig.ts:348-422` - Symlink management for multi-user

### Configuration
- `hlyr/src/config.ts:99-120` - Config file loading
- `hlyr/src/config.ts:218-230` - Config file saving
- `hlyr/src/config.ts:232-234` - Default config path

### Documentation
- `hlyr/THOUGHTS.md` - User-facing documentation
- `hlyr/README.md` - CLI readme with thoughts commands

### Claude Integration
- `.claude/agents/thoughts-locator.md` - Agent for finding thoughts documents
- `.claude/agents/thoughts-analyzer.md` - Agent for analyzing thoughts documents

## Architecture Documentation

### Directory Structure Created by Init

**In code repository:**
```
thoughts/
├── {user}/         → symlink to ~/thoughts/repos/{repo}/{user}
├── shared/         → symlink to ~/thoughts/repos/{repo}/shared
├── global/         → symlink to ~/thoughts/global
├── searchable/     → hard links for search tools (read-only)
│   ├── {user}/
│   ├── shared/
│   └── global/
└── CLAUDE.md       → auto-generated AI context
```

**In thoughts repository (~/thoughts/):**
```
~/thoughts/
├── repos/
│   └── {repo}/
│       ├── {user}/
│       └── shared/
└── global/
    ├── {user}/
    └── shared/
```

### Git Hook Protection Flow

```
Developer commits code
        ↓
Pre-commit hook fires
        ↓
Check: staged files match ^thoughts/?
        ↓
    YES → Error, unstage, exit 1 (prevents commit)
    NO  → Allow commit to proceed
        ↓
Post-commit hook fires
        ↓
Background: humanlayer thoughts sync -m "{commit_message}"
        ↓
Sync: git add -A → commit → pull --rebase → push
```

### Hard Link Strategy

Hard links are used instead of copies because:
1. **No disk space duplication**: Hard links share the same inode
2. **Real-time updates**: Changes to original files are immediately visible
3. **Search tool compatibility**: Tools see regular files, not symlinks
4. **Read-only protection**: Searchable directory files are read-only to prevent accidental edits

Limitation: Hard links cannot cross filesystem boundaries (silently skipped).

## Related Research

No prior research documents found on this topic.

## Open Questions

1. How does the system handle thoughts synchronization conflicts when multiple users edit shared files?
2. What happens if the thoughts repository is on a different filesystem than the code repository (hard link limitation)?
3. How are worktrees handled for the searchable directory creation?
