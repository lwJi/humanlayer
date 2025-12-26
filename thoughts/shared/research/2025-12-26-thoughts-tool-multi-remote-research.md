---
date: 2025-12-26T08:25:52-05:00
researcher: liwei
git_commit: 2884ed5211dced3d1441a5182f044ca90c41117f
branch: local
repository: humanlayer
topic: "Thoughts Tool Multi-Remote Support Research"
tags: [research, codebase, thoughts, multi-remote, standalone-scripts]
status: complete
last_updated: 2025-12-26
last_updated_by: liwei
---

# Research: Thoughts Tool Multi-Remote Support

**Date**: 2025-12-26T08:25:52-05:00
**Researcher**: liwei
**Git Commit**: 2884ed5211dced3d1441a5182f044ca90c41117f
**Branch**: local
**Repository**: humanlayer

## Research Question

How does the "thoughts tool" work, why does it exist, and what files/line numbers are relevant to implementing multi-remote thoughts repos support?

## Summary

The **Thoughts Tool** is a system for managing developer notes, architecture decisions, and development thoughts **separately from code repositories**. It creates a symlink-based architecture that provides seamless access to notes while preventing accidental commits to code repos.

The TypeScript implementation in `hlyr` already has a **profile system** that supports multiple thoughts repositories. The user's standalone scripts currently use a single `thoughtsRepo` but can be extended to support multiple remotes using the same patterns.

## Why the Thoughts Tool Exists

1. **Separation of concerns**: Developer thoughts/notes stay in a dedicated git repo
2. **Accident prevention**: Git hooks prevent committing `thoughts/` to code repos
3. **AI-friendly access**: Structured directory with `searchable/` hard links for tools that don't follow symlinks
4. **Team collaboration**: `shared/` directories for team notes, `{user}/` for personal notes
5. **Cross-project notes**: `global/` directory for notes spanning multiple repositories

## Detailed Findings

### Current Architecture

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

### User's Standalone Scripts

Located in `/Users/liwei/Tools/CLI-Plugins/scripts/`:

| Script | Purpose | Lines |
|--------|---------|-------|
| `thoughts-config-lib.sh` | Shared library for config management | 189 |
| `thoughts-init.sh` | Initialize thoughts for a repository | 402 |
| `thoughts-sync.sh` | Sync thoughts and create searchable directory | 174 |
| `thoughts-status.sh` | Show configuration and git status | 119 |
| `thoughts-config.sh` | View/edit configuration | 86 |
| `thoughts-uninit.sh` | Remove thoughts from repository | 79 |

#### Current Config Structure (scripts)

`~/.config/humanlayer/humanlayer.json`:
```json
{
  "thoughts": {
    "thoughtsRepo": "~/thoughts",
    "reposDir": "repos",
    "globalDir": "global",
    "user": "alice",
    "repoMappings": {
      "/path/to/repo": "repo-name"
    }
  }
}
```

### TypeScript Implementation (Multi-Remote Support)

The TypeScript implementation in `hlyr` has a **profile system** that already supports multiple thoughts repositories.

#### Config Structure with Profiles (`hlyr/src/config.ts:10-18`)

```typescript
export type RepoMappingObject = {
  repo: string
  profile?: string
}

export type ProfileConfig = {
  thoughtsRepo: string
  reposDir: string
  globalDir: string
}
```

Full config example (`hlyr/THOUGHTS.md` and tests):
```json
{
  "thoughts": {
    "thoughtsRepo": "~/thoughts",
    "reposDir": "repos",
    "globalDir": "global",
    "user": "alice",
    "repoMappings": {
      "/path/to/legacy": "legacy-repo",
      "/path/to/work": { "repo": "work-repo", "profile": "work" },
      "/path/to/personal": { "repo": "side-project", "profile": "personal" }
    },
    "profiles": {
      "work": {
        "thoughtsRepo": "~/thoughts-work",
        "reposDir": "projects",
        "globalDir": "shared"
      },
      "personal": {
        "thoughtsRepo": "~/thoughts-personal",
        "reposDir": "repos",
        "globalDir": "global"
      }
    }
  }
}
```

#### Key Multi-Remote Functions

**Profile Resolution** (`hlyr/src/thoughtsConfig.ts:178-222`):
```typescript
export function resolveProfileForRepo(config: ThoughtsConfig, repoPath: string): ResolvedProfileConfig {
  const mapping = config.repoMappings[repoPath]

  // Handle string format (legacy - no profile)
  if (typeof mapping === 'string') {
    return {
      thoughtsRepo: config.thoughtsRepo,
      reposDir: config.reposDir,
      globalDir: config.globalDir,
      profileName: undefined,
    }
  }

  // Handle object format with profile
  if (mapping && typeof mapping === 'object') {
    const profileName = mapping.profile
    if (profileName && config.profiles && config.profiles[profileName]) {
      const profile = config.profiles[profileName]
      return {
        thoughtsRepo: profile.thoughtsRepo,
        reposDir: profile.reposDir,
        globalDir: profile.globalDir,
        profileName,
      }
    }
  }

  // Fallback to default
  return {
    thoughtsRepo: config.thoughtsRepo,
    reposDir: config.reposDir,
    globalDir: config.globalDir,
    profileName: undefined,
  }
}
```

**Getting Repo Name from Mapping** (`hlyr/src/thoughtsConfig.ts:224-244`):
```typescript
export function getRepoNameFromMapping(
  mapping: string | RepoMappingObject | undefined,
): string | undefined {
  if (!mapping) return undefined
  if (typeof mapping === 'string') return mapping
  return mapping.repo
}

export function getProfileNameFromMapping(
  mapping: string | RepoMappingObject | undefined,
): string | undefined {
  if (!mapping) return undefined
  if (typeof mapping === 'string') return undefined
  return mapping.profile
}
```

#### Profile Management Commands

| File | Purpose |
|------|---------|
| `hlyr/src/commands/thoughts/profile/create.ts:34-124` | Create new profile |
| `hlyr/src/commands/thoughts/profile/list.ts:9-55` | List all profiles |
| `hlyr/src/commands/thoughts/profile/show.ts:9-62` | Show profile details |
| `hlyr/src/commands/thoughts/profile/delete.ts:24-100` | Delete a profile |

**Profile Creation** (`profile/create.ts:86-98`):
```typescript
const profileConfig: ProfileConfig = {
  thoughtsRepo,
  reposDir,
  globalDir,
}

if (!config.profiles) {
  config.profiles = {}
}

config.profiles[sanitizedName] = profileConfig
saveThoughtsConfig(config, options)
ensureThoughtsRepoExists(profileConfig)
```

**Using Profile in Init** (`init.ts:604-614`):
```typescript
if (options.profile) {
  config.repoMappings[currentRepo] = {
    repo: mappedName,
    profile: options.profile,
  }
} else {
  config.repoMappings[currentRepo] = mappedName
}
```

### Sync with Profile Support (`sync.ts:218-238`)

```typescript
const mapping = config.repoMappings[currentRepo]
const mappedName = getRepoNameFromMapping(mapping)
const profileConfig = resolveProfileForRepo(config, currentRepo)

// Uses profileConfig.thoughtsRepo for syncing
syncThoughts(profileConfig.thoughtsRepo, options.message || '')
```

## Code References

### User's Standalone Scripts
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-config-lib.sh:55-73` - Config loading
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-config-lib.sh:76-123` - Config saving
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-config-lib.sh:125-139` - Add repo mapping
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-config-lib.sh:157-165` - Get repo mapping
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-init.sh:110-118` - Load config values
- `/Users/liwei/Tools/CLI-Plugins/scripts/thoughts-sync.sh:43-47` - Get config for sync

### TypeScript Implementation
- `hlyr/src/thoughtsConfig.ts:8-22` - ThoughtsConfig and ProfileConfig interfaces
- `hlyr/src/thoughtsConfig.ts:178-222` - `resolveProfileForRepo()` - profile resolution
- `hlyr/src/thoughtsConfig.ts:224-244` - Mapping helper functions
- `hlyr/src/config.ts:10-18` - RepoMappingObject and ProfileConfig types
- `hlyr/src/commands/thoughts/init.ts:400-436` - Profile validation in init
- `hlyr/src/commands/thoughts/init.ts:604-614` - Profile-aware mapping storage
- `hlyr/src/commands/thoughts/sync.ts:218-238` - Profile-aware sync
- `hlyr/src/commands/thoughts/profile/create.ts:34-124` - Profile creation

### Documentation
- `hlyr/THOUGHTS.md` - Complete user documentation
- `thoughts/shared/research/2025-12-25-thoughts-tool-architecture.md` - Architecture research
- `thoughts/shared/plans/2025-12-25-standalone-thoughts-scripts.md` - Scripts implementation plan

## Architecture Documentation

### Multi-Remote Data Model

The profile system allows different code repositories to use different thoughts repositories:

```
Profile "work"                     Profile "personal"
~/thoughts-work/                   ~/thoughts-personal/
├── projects/                      ├── repos/
│   └── work-app/                  │   └── side-project/
│       ├── alice/                 │       ├── alice/
│       └── shared/                │       └── shared/
└── shared/                        └── global/
    └── alice/                         └── alice/
```

### Backward Compatibility

Both mapping formats are supported:
- **String format** (legacy): `"/path": "repo-name"` - uses default config
- **Object format** (profiles): `"/path": { repo: "name", profile: "work" }` - uses profile config

### Profile Resolution Flow

```
Get repo mapping for current path
        ↓
Is mapping a string?
    YES → Use default thoughtsRepo
    NO  ↓
Is mapping an object with profile?
    YES → Look up profile in config.profiles
          Profile exists? → Use profile's thoughtsRepo
          Profile missing? → Fall back to default
    NO  → Use default thoughtsRepo
```

## Historical Context (from thoughts/)

- `thoughts/shared/research/2025-12-25-thoughts-tool-architecture.md` - Previous research on thoughts architecture
- `thoughts/shared/plans/2025-12-25-standalone-thoughts-scripts.md` - Implementation plan for standalone scripts (currently in progress)

The standalone scripts were created because "HumanLayer CLI is not working on this laptop" and needed shell-script equivalents.

## Related Files for Multi-Remote Implementation

To add multi-remote support to the standalone scripts, these are the key areas:

### Config Library Changes Needed
1. `thoughts-config-lib.sh` - Add profile-related functions:
   - `load_profile_config()` - Get profile by name
   - `resolve_profile_for_repo()` - Resolve which profile to use
   - `get_repo_name_from_mapping()` - Handle object mappings
   - Update `save_thoughts_config()` to support profiles

### Script Changes Needed
2. `thoughts-init.sh` - Add:
   - `--profile` flag support
   - Profile validation
   - Object-format repo mappings

3. `thoughts-sync.sh` - Add:
   - Profile resolution before sync
   - Use resolved profile's `thoughtsRepo`

4. New scripts needed:
   - `thoughts-profile-create.sh`
   - `thoughts-profile-list.sh`
   - `thoughts-profile-show.sh`
   - `thoughts-profile-delete.sh`

## Open Questions

1. Should profiles support different git remotes, or just different local paths?
2. How should the searchable directory handle files from multiple profiles?
3. Should global thoughts be shared across all profiles or per-profile?
