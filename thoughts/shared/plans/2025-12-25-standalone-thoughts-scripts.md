# Standalone Thoughts Scripts Implementation Plan

## Overview

Implement standalone shell scripts that replicate the core "thoughts tool" functionality from the `hlyr` TypeScript CLI. These scripts enable developers to manage a separate thoughts repository for developer notes, architecture decisions, and development thoughts while preventing accidental commits to code repositories.

## Current State Analysis

The thoughts tool is fully implemented in TypeScript in `hlyr/src/commands/thoughts/`:
- `init.ts` - Initialize thoughts for a repository (729 lines)
- `sync.ts` - Sync thoughts and create searchable directory (243 lines)
- `status.ts` - Check setup status (207 lines)
- `config.ts` - View/edit configuration (94 lines)
- `uninit.ts` - Remove thoughts setup (101 lines)

The HumanLayer CLI is not working on this laptop, so we need standalone shell script equivalents.

### Key Discoveries:
- Config file: `~/.config/humanlayer/humanlayer.json` with `thoughts` key (`hlyr/src/config.ts:232-234`)
- Git hooks use version 3 with chaining to `.old` hooks (`hlyr/src/commands/thoughts/init.ts:216`)
- Searchable directory uses hard links for search tool compatibility (`hlyr/src/commands/thoughts/sync.ts:101-196`)
- CLAUDE.md template defined in `generateClaudeMd()` (`hlyr/src/commands/thoughts/init.ts:127-186`)

## Desired End State

Six shell scripts installed in `~/bin/`:
1. `thoughts-config-lib.sh` - Shared library (sourced by other scripts)
2. `thoughts-init.sh` - Interactive first-time setup + repo initialization
3. `thoughts-sync.sh` - Create searchable dir + git sync
4. `thoughts-status.sh` - Show config & git status
5. `thoughts-config.sh` - View/edit configuration
6. `thoughts-uninit.sh` - Remove thoughts from repo

All scripts will:
- Use the same config file format as the TypeScript implementation
- Be compatible with the existing thoughts directory structure
- Require `jq` for JSON parsing

## What We're NOT Doing

- Profile support (multiple thoughts repos) - using single thoughts repo location
- Non-interactive mode for init (flags like `--user`, `--repo`)
- Support for worktree-specific behavior in post-commit hook (keeping it simple)
- Automatic installation/PATH setup (user manually adds `~/bin` to PATH)

## Implementation Approach

Create scripts in order of dependency:
1. Shared library first (used by all other scripts)
2. Init (creates config and structure)
3. Sync (most commonly used after init)
4. Status, config, uninit (utility scripts)

Each script will be self-contained with clear error messages and consistent styling.

---

## Phase 1: Shared Configuration Library

### Overview
Create a bash library with shared functions for config management, path expansion, and validation. This library will be sourced by all other scripts.

### Changes Required:

#### 1. Create shared library
**File**: `~/bin/thoughts-config-lib.sh`

```bash
#!/bin/bash
# thoughts-config-lib.sh - Shared library for thoughts scripts
# Source this file: source ~/bin/thoughts-config-lib.sh

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
GRAY='\033[0;90m'
NC='\033[0m' # No Color

# Get default config path
get_config_path() {
    local xdg_config="${XDG_CONFIG_HOME:-$HOME/.config}"
    echo "${xdg_config}/humanlayer/humanlayer.json"
}

# Expand ~ to $HOME in paths
expand_path() {
    local path="$1"
    if [[ "$path" == "~/"* ]]; then
        echo "${HOME}${path:1}"
    else
        echo "$path"
    fi
}

# Check if jq is installed
check_jq() {
    if ! command -v jq &> /dev/null; then
        echo -e "${RED}Error: jq is required but not installed.${NC}"
        echo "Install with: brew install jq (macOS) or apt install jq (Linux)"
        exit 1
    fi
}

# Check if config exists
config_exists() {
    local config_path
    config_path=$(get_config_path)
    [[ -f "$config_path" ]]
}

# Load thoughts config (returns JSON or empty)
load_thoughts_config() {
    local config_path
    config_path=$(get_config_path)

    if [[ -f "$config_path" ]]; then
        jq -r '.thoughts // empty' "$config_path" 2>/dev/null
    fi
}

# Get specific config value
get_config_value() {
    local key="$1"
    local config
    config=$(load_thoughts_config)

    if [[ -n "$config" ]]; then
        echo "$config" | jq -r ".$key // empty"
    fi
}

# Save thoughts config
save_thoughts_config() {
    local thoughts_repo="$1"
    local repos_dir="$2"
    local global_dir="$3"
    local user="$4"
    local repo_mappings="${5:-{}}"

    local config_path
    config_path=$(get_config_path)
    local config_dir
    config_dir=$(dirname "$config_path")

    # Create config directory if needed
    mkdir -p "$config_dir"

    # Build thoughts config
    local thoughts_config
    thoughts_config=$(jq -n \
        --arg thoughtsRepo "$thoughts_repo" \
        --arg reposDir "$repos_dir" \
        --arg globalDir "$global_dir" \
        --arg user "$user" \
        --argjson repoMappings "$repo_mappings" \
        '{
            thoughtsRepo: $thoughtsRepo,
            reposDir: $reposDir,
            globalDir: $globalDir,
            user: $user,
            repoMappings: $repoMappings
        }')

    # Merge with existing config or create new
    if [[ -f "$config_path" ]]; then
        local existing
        existing=$(cat "$config_path")
        echo "$existing" | jq --argjson thoughts "$thoughts_config" '.thoughts = $thoughts' > "$config_path"
    else
        jq -n --argjson thoughts "$thoughts_config" '{thoughts: $thoughts}' > "$config_path"
    fi

    echo -e "${YELLOW}Writing config to ${config_path}${NC}"
    echo -e "${GREEN}Config saved successfully${NC}"
}

# Add repo mapping to config
add_repo_mapping() {
    local repo_path="$1"
    local mapped_name="$2"

    local config_path
    config_path=$(get_config_path)

    if [[ -f "$config_path" ]]; then
        local updated
        updated=$(jq --arg repo "$repo_path" --arg name "$mapped_name" \
            '.thoughts.repoMappings[$repo] = $name' "$config_path")
        echo "$updated" > "$config_path"
    fi
}

# Remove repo mapping from config
remove_repo_mapping() {
    local repo_path="$1"

    local config_path
    config_path=$(get_config_path)

    if [[ -f "$config_path" ]]; then
        local updated
        updated=$(jq --arg repo "$repo_path" \
            'del(.thoughts.repoMappings[$repo])' "$config_path")
        echo "$updated" > "$config_path"
    fi
}

# Get repo mapping for current directory
get_repo_mapping() {
    local repo_path="${1:-$(pwd)}"
    local config
    config=$(load_thoughts_config)

    if [[ -n "$config" ]]; then
        echo "$config" | jq -r --arg repo "$repo_path" '.repoMappings[$repo] // empty'
    fi
}

# Sanitize directory name (replace non-alphanumeric with _)
sanitize_name() {
    echo "$1" | sed 's/[^a-zA-Z0-9_-]/_/g'
}

# Check if current directory is a git repo
is_git_repo() {
    git rev-parse --git-dir &>/dev/null
}

# Get repo name from path
get_repo_name_from_path() {
    basename "$1"
}

# Check if thoughts directory exists
thoughts_dir_exists() {
    [[ -d "$(pwd)/thoughts" ]]
}
```

### Success Criteria:

#### Automated Verification:
- [x] Library file exists: `test -f ~/bin/thoughts-config-lib.sh`
- [x] Library is sourceable without errors: `bash -c 'source ~/bin/thoughts-config-lib.sh && echo "Sourceable: OK"'`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-config-lib.sh`

#### Manual Verification:
- [ ] Functions work when sourced in interactive shell

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Phase 2: thoughts-init.sh

### Overview
Interactive script to initialize thoughts for a repository. Handles first-time global setup and per-repository configuration.

### Changes Required:

#### 1. Create init script
**File**: `~/bin/thoughts-init.sh`

```bash
#!/bin/bash
# thoughts-init.sh - Initialize thoughts for a repository
set -e

# Source shared library
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/thoughts-config-lib.sh"

check_jq

# Check if we're in a git repository
if ! is_git_repo; then
    echo -e "${RED}Error: Not in a git repository${NC}"
    exit 1
fi

CURRENT_REPO=$(pwd)

# Load existing config
CONFIG=$(load_thoughts_config)

# First-time setup if no config exists
if [[ -z "$CONFIG" ]]; then
    echo -e "${BLUE}=== Initial Thoughts Setup ===${NC}"
    echo ""
    echo "First, let's configure your global thoughts system."
    echo ""

    # Get thoughts repository location
    DEFAULT_REPO="$HOME/thoughts"
    echo -e "${GRAY}This is where all your thoughts across all projects will be stored.${NC}"
    read -p "Thoughts repository location [$DEFAULT_REPO]: " THOUGHTS_REPO
    THOUGHTS_REPO="${THOUGHTS_REPO:-$DEFAULT_REPO}"

    # Get directory names
    echo ""
    echo -e "${GRAY}Your thoughts will be organized into two main directories:${NC}"
    echo -e "${GRAY}- Repository-specific thoughts (one subdirectory per project)${NC}"
    echo -e "${GRAY}- Global thoughts (shared across all projects)${NC}"
    echo ""

    read -p "Directory name for repository-specific thoughts [repos]: " REPOS_DIR
    REPOS_DIR="${REPOS_DIR:-repos}"

    read -p "Directory name for global thoughts [global]: " GLOBAL_DIR
    GLOBAL_DIR="${GLOBAL_DIR:-global}"

    # Get username
    echo ""
    DEFAULT_USER="${USER:-user}"
    while true; do
        read -p "Your username [$DEFAULT_USER]: " USERNAME
        USERNAME="${USERNAME:-$DEFAULT_USER}"

        if [[ "${USERNAME,,}" == "global" ]]; then
            echo -e "${RED}Username cannot be \"global\" as it's reserved for cross-project thoughts.${NC}"
        else
            break
        fi
    done

    # Show what will be created
    echo ""
    echo -e "${YELLOW}Creating thoughts structure:${NC}"
    echo -e "  ${CYAN}${THOUGHTS_REPO}${NC}/"
    echo -e "    ├── ${CYAN}${REPOS_DIR}${NC}/     ${GRAY}(project-specific thoughts)${NC}"
    echo -e "    └── ${CYAN}${GLOBAL_DIR}${NC}/    ${GRAY}(cross-project thoughts)${NC}"
    echo ""

    # Create thoughts repo directory
    EXPANDED_REPO=$(expand_path "$THOUGHTS_REPO")
    mkdir -p "${EXPANDED_REPO}/${REPOS_DIR}"
    mkdir -p "${EXPANDED_REPO}/${GLOBAL_DIR}"

    # Initialize git in thoughts repo if needed
    if [[ ! -d "${EXPANDED_REPO}/.git" ]] && [[ ! -f "${EXPANDED_REPO}/.git" ]]; then
        git -C "$EXPANDED_REPO" init

        # Create .gitignore
        cat > "${EXPANDED_REPO}/.gitignore" << 'GITIGNORE'
# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
.idea/
*.swp
*.swo
*~

# Temporary files
*.tmp
*.bak
GITIGNORE

        git -C "$EXPANDED_REPO" add .gitignore
        git -C "$EXPANDED_REPO" commit -m "Initial thoughts repository setup"
    fi

    # Save initial config
    save_thoughts_config "$THOUGHTS_REPO" "$REPOS_DIR" "$GLOBAL_DIR" "$USERNAME" "{}"
    echo -e "${GREEN}✅ Global thoughts configuration created${NC}"
    echo ""

    # Reload config
    CONFIG=$(load_thoughts_config)
fi

# Get config values
THOUGHTS_REPO=$(echo "$CONFIG" | jq -r '.thoughtsRepo')
REPOS_DIR=$(echo "$CONFIG" | jq -r '.reposDir')
GLOBAL_DIR=$(echo "$CONFIG" | jq -r '.globalDir')
USERNAME=$(echo "$CONFIG" | jq -r '.user')
EXPANDED_REPO=$(expand_path "$THOUGHTS_REPO")

# Check if current repo already has a mapping
MAPPED_NAME=$(get_repo_mapping "$CURRENT_REPO")

if [[ -z "$MAPPED_NAME" ]]; then
    echo -e "${BLUE}=== Repository Setup ===${NC}"
    echo ""
    echo -e "Setting up thoughts for: ${CYAN}${CURRENT_REPO}${NC}"
    echo ""
    echo -e "${GRAY}This will create a subdirectory in ${THOUGHTS_REPO}/${REPOS_DIR}/${NC}"
    echo -e "${GRAY}to store thoughts specific to this repository.${NC}"
    echo ""

    # Check for existing repos
    REPOS_PATH="${EXPANDED_REPO}/${REPOS_DIR}"
    EXISTING_REPOS=()
    if [[ -d "$REPOS_PATH" ]]; then
        while IFS= read -r -d '' dir; do
            name=$(basename "$dir")
            [[ ! "$name" =~ ^\. ]] && EXISTING_REPOS+=("$name")
        done < <(find "$REPOS_PATH" -maxdepth 1 -type d -print0 2>/dev/null | tail -n +2)
    fi

    if [[ ${#EXISTING_REPOS[@]} -gt 0 ]]; then
        echo "Select or create a thoughts directory for this repository:"
        echo ""

        for i in "${!EXISTING_REPOS[@]}"; do
            echo "  [$((i+1))] Use existing: ${EXISTING_REPOS[$i]}"
        done
        echo "  [$((${#EXISTING_REPOS[@]}+1))] → Create new directory"
        echo ""

        while true; do
            read -p "Select option: " SELECTION
            if [[ "$SELECTION" =~ ^[0-9]+$ ]] && [[ "$SELECTION" -ge 1 ]] && [[ "$SELECTION" -le $((${#EXISTING_REPOS[@]}+1)) ]]; then
                break
            fi
            echo -e "${RED}Invalid selection. Please try again.${NC}"
        done

        if [[ "$SELECTION" -eq $((${#EXISTING_REPOS[@]}+1)) ]]; then
            # Create new
            DEFAULT_NAME=$(get_repo_name_from_path "$CURRENT_REPO")
            echo ""
            echo -e "${GRAY}This name will be used for the directory: ${THOUGHTS_REPO}/${REPOS_DIR}/[name]${NC}"
            read -p "Directory name for this project's thoughts [$DEFAULT_NAME]: " MAPPED_NAME
            MAPPED_NAME="${MAPPED_NAME:-$DEFAULT_NAME}"
            MAPPED_NAME=$(sanitize_name "$MAPPED_NAME")
            echo -e "${GREEN}✓ Will create: ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}${NC}"
        else
            MAPPED_NAME="${EXISTING_REPOS[$((SELECTION-1))]}"
            echo -e "${GREEN}✓ Will use existing: ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}${NC}"
        fi
    else
        # No existing repos
        DEFAULT_NAME=$(get_repo_name_from_path "$CURRENT_REPO")
        echo -e "${GRAY}This name will be used for the directory: ${THOUGHTS_REPO}/${REPOS_DIR}/[name]${NC}"
        read -p "Directory name for this project's thoughts [$DEFAULT_NAME]: " MAPPED_NAME
        MAPPED_NAME="${MAPPED_NAME:-$DEFAULT_NAME}"
        MAPPED_NAME=$(sanitize_name "$MAPPED_NAME")
        echo -e "${GREEN}✓ Will create: ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}${NC}"
    fi

    echo ""

    # Save repo mapping
    add_repo_mapping "$CURRENT_REPO" "$MAPPED_NAME"
fi

# Create directory structure in thoughts repo
REPO_THOUGHTS_PATH="${EXPANDED_REPO}/${REPOS_DIR}/${MAPPED_NAME}"
mkdir -p "${REPO_THOUGHTS_PATH}/${USERNAME}"
mkdir -p "${REPO_THOUGHTS_PATH}/shared"
mkdir -p "${EXPANDED_REPO}/${GLOBAL_DIR}/${USERNAME}"
mkdir -p "${EXPANDED_REPO}/${GLOBAL_DIR}/shared"

# Create README files if they don't exist
if [[ ! -f "${REPO_THOUGHTS_PATH}/README.md" ]]; then
    cat > "${REPO_THOUGHTS_PATH}/README.md" << EOF
# ${MAPPED_NAME} Thoughts

This directory contains thoughts and notes specific to the ${MAPPED_NAME} repository.

- \`${USERNAME}/\` - Your personal notes for this repository
- \`shared/\` - Team-shared notes for this repository
EOF
fi

if [[ ! -f "${EXPANDED_REPO}/${GLOBAL_DIR}/README.md" ]]; then
    cat > "${EXPANDED_REPO}/${GLOBAL_DIR}/README.md" << EOF
# Global Thoughts

This directory contains thoughts and notes that apply across all repositories.

- \`${USERNAME}/\` - Your personal cross-repository notes
- \`shared/\` - Team-shared cross-repository notes
EOF
fi

# Remove existing thoughts directory if present
THOUGHTS_DIR="${CURRENT_REPO}/thoughts"
if [[ -d "$THOUGHTS_DIR" ]]; then
    # Handle searchable directory permissions
    if [[ -d "${THOUGHTS_DIR}/searchable" ]]; then
        chmod -R 755 "${THOUGHTS_DIR}/searchable" 2>/dev/null || true
    fi
    rm -rf "$THOUGHTS_DIR"
fi

# Create thoughts directory and symlinks
mkdir -p "$THOUGHTS_DIR"

ln -s "${REPO_THOUGHTS_PATH}/${USERNAME}" "${THOUGHTS_DIR}/${USERNAME}"
ln -s "${REPO_THOUGHTS_PATH}/shared" "${THOUGHTS_DIR}/shared"
ln -s "${EXPANDED_REPO}/${GLOBAL_DIR}" "${THOUGHTS_DIR}/global"

# Check for other users and create symlinks
if [[ -d "$REPO_THOUGHTS_PATH" ]]; then
    for user_dir in "${REPO_THOUGHTS_PATH}"/*/; do
        user_name=$(basename "$user_dir")
        if [[ "$user_name" != "shared" ]] && [[ "$user_name" != "$USERNAME" ]] && [[ ! "$user_name" =~ ^\. ]]; then
            if [[ ! -L "${THOUGHTS_DIR}/${user_name}" ]]; then
                ln -s "${REPO_THOUGHTS_PATH}/${user_name}" "${THOUGHTS_DIR}/${user_name}"
                echo -e "${GREEN}✓ Added symlink for user: ${user_name}${NC}"
            fi
        fi
    done
fi

# Pull latest thoughts if remote exists
if git -C "$EXPANDED_REPO" remote get-url origin &>/dev/null; then
    if git -C "$EXPANDED_REPO" pull --rebase 2>/dev/null; then
        echo -e "${GREEN}✓ Pulled latest thoughts from remote${NC}"
    fi
fi

# Generate CLAUDE.md
REPOS_PATH_DISPLAY="${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}"
GLOBAL_PATH_DISPLAY="${THOUGHTS_REPO}/global"

cat > "${THOUGHTS_DIR}/CLAUDE.md" << EOF
# Thoughts Directory Structure

This directory contains developer thoughts and notes for the ${MAPPED_NAME} repository.
It is managed by the HumanLayer thoughts system and should not be committed to the code repository.

## Structure

- \`${USERNAME}/\` → Your personal notes for this repository (symlink to ${REPOS_PATH_DISPLAY}/${USERNAME})
- \`shared/\` → Team-shared notes for this repository (symlink to ${REPOS_PATH_DISPLAY}/shared)
- \`global/\` → Cross-repository thoughts (symlink to ${GLOBAL_PATH_DISPLAY})
  - \`${USERNAME}/\` - Your personal notes that apply across all repositories
  - \`shared/\` - Team-shared notes that apply across all repositories
- \`searchable/\` → Hard links for searching (auto-generated)

## Searching in Thoughts

The \`searchable/\` directory contains hard links to all thoughts files accessible in this repository. This allows search tools to find content without following symlinks.

**IMPORTANT**:
- Files in \`thoughts/searchable/\` are hard links to the original files (editing either updates both)
- For clarity and consistency, always reference files by their canonical path (e.g., \`thoughts/${USERNAME}/todo.md\`, not \`thoughts/searchable/${USERNAME}/todo.md\`)
- The \`searchable/\` directory is automatically updated when you run \`thoughts-sync.sh\`

This design ensures that:
1. Search tools can find all your thoughts content easily
2. The symlink structure remains intact for git operations
3. Files remain editable while maintaining consistent path references

## Usage

Create markdown files in these directories to document:
- Architecture decisions
- Design notes
- TODO items
- Investigation results
- Any other development thoughts

Quick access:
- \`thoughts/${USERNAME}/\` for your repo-specific notes (most common)
- \`thoughts/global/${USERNAME}/\` for your cross-repo notes

These files will be automatically synchronized with your thoughts repository when you commit code changes.

## Important

- Never commit the thoughts/ directory to your code repository
- The git pre-commit hook will prevent accidental commits
- Use \`thoughts-sync.sh\` to manually sync changes
- Use \`thoughts-status.sh\` to see sync status
EOF

# Setup git hooks
HOOK_VERSION="3"
GIT_COMMON_DIR=$(git rev-parse --git-common-dir)
HOOKS_DIR="${GIT_COMMON_DIR}/hooks"
mkdir -p "$HOOKS_DIR"

# Pre-commit hook
PRE_COMMIT_PATH="${HOOKS_DIR}/pre-commit"
PRE_COMMIT_CONTENT="#!/bin/bash
# HumanLayer thoughts protection - prevent committing thoughts directory
# Version: ${HOOK_VERSION}

if git diff --cached --name-only | grep -q \"^thoughts/\"; then
    echo \"❌ Cannot commit thoughts/ to code repository\"
    echo \"The thoughts directory should only exist in your separate thoughts repository.\"
    git reset HEAD -- thoughts/
    exit 1
fi

# Call any existing pre-commit hook
if [ -f \"${PRE_COMMIT_PATH}.old\" ]; then
    \"${PRE_COMMIT_PATH}.old\" \"\$@\"
fi
"

# Post-commit hook
POST_COMMIT_PATH="${HOOKS_DIR}/post-commit"
POST_COMMIT_CONTENT="#!/bin/bash
# HumanLayer thoughts auto-sync
# Version: ${HOOK_VERSION}

# Check if we're in a worktree
if [ -f .git ]; then
    # Skip auto-sync in worktrees
    exit 0
fi

# Get the commit message
COMMIT_MSG=\$(git log -1 --pretty=%B)

# Auto-sync thoughts after each commit
thoughts-sync.sh --message \"Auto-sync with commit: \$COMMIT_MSG\" >/dev/null 2>&1 &

# Call any existing post-commit hook
if [ -f \"${POST_COMMIT_PATH}.old\" ]; then
    \"${POST_COMMIT_PATH}.old\" \"\$@\"
fi
"

UPDATED_HOOKS=()

# Install pre-commit hook
if [[ -f "$PRE_COMMIT_PATH" ]]; then
    if ! grep -q "HumanLayer thoughts" "$PRE_COMMIT_PATH"; then
        mv "$PRE_COMMIT_PATH" "${PRE_COMMIT_PATH}.old"
    fi
fi
echo "$PRE_COMMIT_CONTENT" > "$PRE_COMMIT_PATH"
chmod 755 "$PRE_COMMIT_PATH"
UPDATED_HOOKS+=("pre-commit")

# Install post-commit hook
if [[ -f "$POST_COMMIT_PATH" ]]; then
    if ! grep -q "HumanLayer thoughts" "$POST_COMMIT_PATH"; then
        mv "$POST_COMMIT_PATH" "${POST_COMMIT_PATH}.old"
    fi
fi
echo "$POST_COMMIT_CONTENT" > "$POST_COMMIT_PATH"
chmod 755 "$POST_COMMIT_PATH"
UPDATED_HOOKS+=("post-commit")

if [[ ${#UPDATED_HOOKS[@]} -gt 0 ]]; then
    echo -e "${YELLOW}✓ Updated git hooks: ${UPDATED_HOOKS[*]}${NC}"
fi

echo -e "${GREEN}✅ Thoughts setup complete!${NC}"
echo ""
echo -e "${BLUE}=== Summary ===${NC}"
echo ""
echo "Repository structure created:"
echo -e "  ${CYAN}${CURRENT_REPO}${NC}/"
echo "    └── thoughts/"
echo -e "         ├── ${USERNAME}/     ${GRAY}→ ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}/${USERNAME}/${NC}"
echo -e "         ├── shared/      ${GRAY}→ ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}/shared/${NC}"
echo -e "         └── global/      ${GRAY}→ ${THOUGHTS_REPO}/${GLOBAL_DIR}/${NC}"
echo -e "             ├── ${USERNAME}/     ${GRAY}(your cross-repo notes)${NC}"
echo -e "             └── shared/  ${GRAY}(team cross-repo notes)${NC}"
echo ""
echo "Protection enabled:"
echo -e "  ${GREEN}✓${NC} Pre-commit hook: Prevents committing thoughts/"
echo -e "  ${GREEN}✓${NC} Post-commit hook: Auto-syncs thoughts after commits"
echo ""
echo "Next steps:"
echo -e "  1. Run ${CYAN}thoughts-sync.sh${NC} to create the searchable index"
echo -e "  2. Create markdown files in ${CYAN}thoughts/${USERNAME}/${NC} for your notes"
echo -e "  3. Your thoughts will sync automatically when you commit code"
echo -e "  4. Run ${CYAN}thoughts-status.sh${NC} to check sync status"
```

### Success Criteria:

#### Automated Verification:
- [x] Script file exists and is executable: `test -x ~/bin/thoughts-init.sh`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-init.sh` (info-level findings only, no warnings/errors)
- [x] Script runs without syntax errors: `bash -n ~/bin/thoughts-init.sh`

#### Manual Verification:
- [ ] Run in a test git repository - interactive prompts appear correctly
- [ ] Config file created at `~/.config/humanlayer/humanlayer.json`
- [ ] Thoughts directory structure created with correct symlinks
- [ ] Git hooks installed and executable
- [ ] CLAUDE.md generated with correct content

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Phase 3: thoughts-sync.sh

### Overview
Sync thoughts by creating the searchable directory with hard links and synchronizing with the git remote.

### Changes Required:

#### 1. Create sync script
**File**: `~/bin/thoughts-sync.sh`

```bash
#!/bin/bash
# thoughts-sync.sh - Sync thoughts and create searchable directory
set -e

# Source shared library
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/thoughts-config-lib.sh"

check_jq

# Parse arguments
MESSAGE=""
while [[ $# -gt 0 ]]; do
    case $1 in
        -m|--message)
            MESSAGE="$2"
            shift 2
            ;;
        *)
            shift
            ;;
    esac
done

# Check config exists
CONFIG=$(load_thoughts_config)
if [[ -z "$CONFIG" ]]; then
    echo -e "${RED}Error: Thoughts not configured. Run thoughts-init.sh first.${NC}"
    exit 1
fi

# Check thoughts directory exists
CURRENT_REPO=$(pwd)
THOUGHTS_DIR="${CURRENT_REPO}/thoughts"

if [[ ! -d "$THOUGHTS_DIR" ]]; then
    echo -e "${RED}Error: Thoughts not initialized for this repository.${NC}"
    echo "Run thoughts-init.sh to set up thoughts."
    exit 1
fi

# Get config values
THOUGHTS_REPO=$(echo "$CONFIG" | jq -r '.thoughtsRepo')
REPOS_DIR=$(echo "$CONFIG" | jq -r '.reposDir')
USERNAME=$(echo "$CONFIG" | jq -r '.user')
EXPANDED_REPO=$(expand_path "$THOUGHTS_REPO")
MAPPED_NAME=$(get_repo_mapping "$CURRENT_REPO")

# Update symlinks for new users
if [[ -n "$MAPPED_NAME" ]]; then
    REPO_THOUGHTS_PATH="${EXPANDED_REPO}/${REPOS_DIR}/${MAPPED_NAME}"
    if [[ -d "$REPO_THOUGHTS_PATH" ]]; then
        for user_dir in "${REPO_THOUGHTS_PATH}"/*/; do
            user_name=$(basename "$user_dir")
            if [[ "$user_name" != "shared" ]] && [[ "$user_name" != "$USERNAME" ]] && [[ ! "$user_name" =~ ^\. ]]; then
                if [[ ! -L "${THOUGHTS_DIR}/${user_name}" ]]; then
                    ln -s "${REPO_THOUGHTS_PATH}/${user_name}" "${THOUGHTS_DIR}/${user_name}"
                    echo -e "${GREEN}✓ Added symlink for new user: ${user_name}${NC}"
                fi
            fi
        done
    fi
fi

# Create searchable directory
echo -e "${BLUE}Creating searchable index...${NC}"

SEARCH_DIR="${THOUGHTS_DIR}/searchable"
OLD_SEARCH_DIR="${THOUGHTS_DIR}/.search"

# Remove old directories
for dir in "$SEARCH_DIR" "$OLD_SEARCH_DIR"; do
    if [[ -d "$dir" ]]; then
        chmod -R 755 "$dir" 2>/dev/null || true
        rm -rf "$dir"
    fi
done

mkdir -p "$SEARCH_DIR"

# Find all files following symlinks and create hard links
LINKED_COUNT=0

# Function to find files recursively following symlinks
find_and_link_files() {
    local src_dir="$1"
    local rel_path="$2"

    # Skip hidden directories and files
    for entry in "$src_dir"/*; do
        [[ -e "$entry" ]] || continue

        local name=$(basename "$entry")
        [[ "$name" =~ ^\. ]] && continue
        [[ "$name" == "CLAUDE.md" ]] && continue
        [[ "$name" == "searchable" ]] && continue

        local new_rel="${rel_path}${name}"

        if [[ -d "$entry" ]]; then
            find_and_link_files "$entry" "${new_rel}/"
        elif [[ -f "$entry" ]]; then
            # Resolve symlinks to get real path
            local real_path=$(realpath "$entry" 2>/dev/null) || continue

            # Create target directory
            local target_dir="${SEARCH_DIR}/${rel_path}"
            mkdir -p "$target_dir"

            # Create hard link
            local target_path="${SEARCH_DIR}/${new_rel}"
            if ln "$real_path" "$target_path" 2>/dev/null; then
                ((LINKED_COUNT++))
            fi
        fi
    done
}

# Start finding files from each top-level directory
for top_dir in "$THOUGHTS_DIR"/*/; do
    [[ -d "$top_dir" ]] || continue
    name=$(basename "$top_dir")
    [[ "$name" == "searchable" ]] && continue
    [[ "$name" =~ ^\. ]] && continue

    find_and_link_files "$top_dir" "${name}/"
done

echo -e "${GRAY}Created ${LINKED_COUNT} hard links in searchable directory${NC}"

# Sync thoughts git repository
echo -e "${BLUE}Syncing thoughts...${NC}"

cd "$EXPANDED_REPO"

# Stage all changes
git add -A

# Check for changes
if git status --porcelain | grep -q .; then
    # Commit changes
    COMMIT_MSG="${MESSAGE:-Sync thoughts - $(date -Iseconds)}"
    git commit -m "$COMMIT_MSG"
    echo -e "${GREEN}✅ Thoughts synchronized${NC}"
else
    echo -e "${GRAY}No changes to commit${NC}"
fi

# Pull with rebase
if git pull --rebase 2>/dev/null; then
    : # Success, continue
else
    # Check for conflicts
    if git status | grep -q "rebase in progress"; then
        echo -e "${RED}Error: Merge conflict detected in thoughts repository${NC}"
        echo -e "${RED}Please resolve conflicts manually in: ${EXPANDED_REPO}${NC}"
        echo -e "${RED}Then run \"git rebase --continue\" and \"thoughts-sync.sh\" again${NC}"
        exit 1
    fi
fi

# Push if remote exists
if git remote get-url origin &>/dev/null; then
    echo -e "${GRAY}Pushing to remote...${NC}"
    if git push 2>/dev/null; then
        echo -e "${GREEN}✅ Pushed to remote${NC}"
    else
        echo -e "${YELLOW}⚠️  Could not push to remote. You may need to push manually.${NC}"
    fi
else
    echo -e "${YELLOW}ℹ️  No remote configured for thoughts repository${NC}"
fi
```

### Success Criteria:

#### Automated Verification:
- [x] Script file exists and is executable: `test -x ~/bin/thoughts-sync.sh`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-sync.sh`
- [x] Script runs without syntax errors: `bash -n ~/bin/thoughts-sync.sh`

#### Manual Verification:
- [ ] Run in initialized repo - searchable directory created
- [ ] Hard links correctly point to real files
- [ ] Git commit created in thoughts repo
- [ ] Changes pushed to remote (if configured)

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Phase 4: thoughts-status.sh

### Overview
Display thoughts configuration and git status information.

### Changes Required:

#### 1. Create status script
**File**: `~/bin/thoughts-status.sh`

```bash
#!/bin/bash
# thoughts-status.sh - Show thoughts configuration and status
set -e

# Source shared library
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/thoughts-config-lib.sh"

check_jq

# Check config exists
CONFIG=$(load_thoughts_config)
if [[ -z "$CONFIG" ]]; then
    echo -e "${RED}Error: Thoughts not configured. Run thoughts-init.sh first.${NC}"
    exit 1
fi

# Get config values
THOUGHTS_REPO=$(echo "$CONFIG" | jq -r '.thoughtsRepo')
REPOS_DIR=$(echo "$CONFIG" | jq -r '.reposDir')
GLOBAL_DIR=$(echo "$CONFIG" | jq -r '.globalDir')
USERNAME=$(echo "$CONFIG" | jq -r '.user')
REPO_COUNT=$(echo "$CONFIG" | jq '.repoMappings | length')
EXPANDED_REPO=$(expand_path "$THOUGHTS_REPO")

echo -e "${BLUE}Thoughts Repository Status${NC}"
echo -e "${GRAY}==================================================${NC}"
echo ""

# Show configuration
echo -e "${YELLOW}Configuration:${NC}"
echo -e "  Repository: ${CYAN}${THOUGHTS_REPO}${NC}"
echo -e "  Repos directory: ${CYAN}${REPOS_DIR}${NC}"
echo -e "  Global directory: ${CYAN}${GLOBAL_DIR}${NC}"
echo -e "  User: ${CYAN}${USERNAME}${NC}"
echo -e "  Mapped repos: ${CYAN}${REPO_COUNT}${NC}"
echo ""

# Check current repo mapping
CURRENT_REPO=$(pwd)
MAPPED_NAME=$(get_repo_mapping "$CURRENT_REPO")

if [[ -n "$MAPPED_NAME" ]]; then
    echo -e "${YELLOW}Current Repository:${NC}"
    echo -e "  Path: ${CYAN}${CURRENT_REPO}${NC}"
    echo -e "  Thoughts directory: ${CYAN}${REPOS_DIR}/${MAPPED_NAME}${NC}"

    THOUGHTS_DIR="${CURRENT_REPO}/thoughts"
    if [[ -d "$THOUGHTS_DIR" ]]; then
        echo -e "  Status: ${GREEN}✓ Initialized${NC}"
    else
        echo -e "  Status: ${RED}✗ Not initialized${NC}"
    fi
else
    echo -e "${YELLOW}Current repository not mapped to thoughts${NC}"
fi
echo ""

# Show thoughts repository git status
echo -e "${YELLOW}Thoughts Repository Git Status:${NC}"

if [[ -d "$EXPANDED_REPO" ]]; then
    cd "$EXPANDED_REPO"

    # Git status
    GIT_STATUS=$(git status -sb 2>/dev/null || echo "Not a git repository")
    echo -e "  $GIT_STATUS"

    # Remote status
    if git remote get-url origin &>/dev/null; then
        git fetch 2>/dev/null || true

        STATUS=$(git status -sb 2>/dev/null)
        if echo "$STATUS" | grep -q "ahead"; then
            AHEAD=$(echo "$STATUS" | grep -oP 'ahead \K\d+' || echo "?")
            echo -e "  Remote: ${YELLOW}${AHEAD} commits ahead of remote${NC}"
        elif echo "$STATUS" | grep -q "behind"; then
            BEHIND=$(echo "$STATUS" | grep -oP 'behind \K\d+' || echo "?")
            echo -e "  Remote: ${YELLOW}${BEHIND} commits behind remote${NC}"
        else
            echo -e "  Remote: ${GREEN}Up to date with remote${NC}"
        fi
    else
        echo -e "  Remote: ${GRAY}No remote configured${NC}"
    fi

    # Last commit
    LAST_COMMIT=$(git log -1 --pretty=format:"%h %s (%cr)" 2>/dev/null || echo "No commits yet")
    echo -e "  Last commit: $LAST_COMMIT"
    echo ""

    # Show uncommitted changes
    CHANGES=$(git status --porcelain 2>/dev/null)
    if [[ -n "$CHANGES" ]]; then
        echo -e "${YELLOW}Uncommitted changes:${NC}"
        while IFS= read -r line; do
            STATUS="${line:0:2}"
            FILE="${line:3}"

            case "$STATUS" in
                "M "*|" M") STATUS_TEXT="modified" ;;
                "A "*) STATUS_TEXT="added" ;;
                "D "*) STATUS_TEXT="deleted" ;;
                "??"*) STATUS_TEXT="untracked" ;;
                "R "*) STATUS_TEXT="renamed" ;;
                *) STATUS_TEXT="changed" ;;
            esac

            printf "  ${YELLOW}%-10s${NC} %s\n" "$STATUS_TEXT" "$FILE"
        done <<< "$CHANGES"
        echo ""
        echo -e "${GRAY}Run \"thoughts-sync.sh\" to commit these changes${NC}"
    else
        echo -e "${GREEN}✓ No uncommitted changes${NC}"
    fi
else
    echo -e "${RED}Thoughts repository not found at ${EXPANDED_REPO}${NC}"
fi
```

### Success Criteria:

#### Automated Verification:
- [x] Script file exists and is executable: `test -x ~/bin/thoughts-status.sh`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-status.sh`
- [x] Script runs without syntax errors: `bash -n ~/bin/thoughts-status.sh`

#### Manual Verification:
- [ ] Run in initialized repo - shows correct configuration
- [ ] Git status displayed correctly
- [ ] Remote status shown when available
- [ ] Uncommitted changes listed

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Phase 5: thoughts-config.sh

### Overview
View and edit thoughts configuration.

### Changes Required:

#### 1. Create config script
**File**: `~/bin/thoughts-config.sh`

```bash
#!/bin/bash
# thoughts-config.sh - View and edit thoughts configuration
set -e

# Source shared library
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/thoughts-config-lib.sh"

check_jq

# Parse arguments
EDIT=false
JSON=false
while [[ $# -gt 0 ]]; do
    case $1 in
        -e|--edit)
            EDIT=true
            shift
            ;;
        -j|--json)
            JSON=true
            shift
            ;;
        *)
            shift
            ;;
    esac
done

CONFIG_PATH=$(get_config_path)

# Handle edit mode
if [[ "$EDIT" == true ]]; then
    EDITOR="${EDITOR:-vi}"
    exec "$EDITOR" "$CONFIG_PATH"
fi

# Load configuration
CONFIG=$(load_thoughts_config)

if [[ -z "$CONFIG" ]]; then
    echo -e "${RED}No thoughts configuration found.${NC}"
    echo "Run thoughts-init.sh to create one."
    exit 1
fi

# Handle JSON output
if [[ "$JSON" == true ]]; then
    echo "$CONFIG" | jq .
    exit 0
fi

# Get config values
THOUGHTS_REPO=$(echo "$CONFIG" | jq -r '.thoughtsRepo')
REPOS_DIR=$(echo "$CONFIG" | jq -r '.reposDir')
GLOBAL_DIR=$(echo "$CONFIG" | jq -r '.globalDir')
USERNAME=$(echo "$CONFIG" | jq -r '.user')

# Display configuration
echo -e "${BLUE}Thoughts Configuration${NC}"
echo -e "${GRAY}==================================================${NC}"
echo ""

echo -e "${YELLOW}Settings:${NC}"
echo -e "  Config file: ${CYAN}${CONFIG_PATH}${NC}"
echo -e "  Thoughts repository: ${CYAN}${THOUGHTS_REPO}${NC}"
echo -e "  Repos directory: ${CYAN}${REPOS_DIR}${NC}"
echo -e "  Global directory: ${CYAN}${GLOBAL_DIR}${NC}"
echo -e "  User: ${CYAN}${USERNAME}${NC}"
echo ""

echo -e "${YELLOW}Repository Mappings:${NC}"
MAPPINGS=$(echo "$CONFIG" | jq -r '.repoMappings | to_entries[] | "\(.key)\t\(.value)"' 2>/dev/null)

if [[ -z "$MAPPINGS" ]]; then
    echo -e "${GRAY}  No repositories mapped yet${NC}"
else
    while IFS=$'\t' read -r repo name; do
        echo -e "  ${CYAN}${repo}${NC}"
        echo -e "    → ${GREEN}${REPOS_DIR}/${name}${NC}"
    done <<< "$MAPPINGS"
fi

echo ""
echo -e "${GRAY}To edit configuration, run: thoughts-config.sh --edit${NC}"
```

### Success Criteria:

#### Automated Verification:
- [x] Script file exists and is executable: `test -x ~/bin/thoughts-config.sh`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-config.sh`
- [x] Script runs without syntax errors: `bash -n ~/bin/thoughts-config.sh`

#### Manual Verification:
- [ ] Run with no args - shows formatted config
- [ ] Run with `--json` - outputs valid JSON
- [ ] Run with `--edit` - opens editor

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Phase 6: thoughts-uninit.sh

### Overview
Remove thoughts setup from a repository while preserving actual thoughts content.

### Changes Required:

#### 1. Create uninit script
**File**: `~/bin/thoughts-uninit.sh`

```bash
#!/bin/bash
# thoughts-uninit.sh - Remove thoughts setup from current repository
set -e

# Source shared library
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/thoughts-config-lib.sh"

check_jq

# Parse arguments
FORCE=false
while [[ $# -gt 0 ]]; do
    case $1 in
        -f|--force)
            FORCE=true
            shift
            ;;
        *)
            shift
            ;;
    esac
done

CURRENT_REPO=$(pwd)
THOUGHTS_DIR="${CURRENT_REPO}/thoughts"

# Check if thoughts directory exists
if [[ ! -d "$THOUGHTS_DIR" ]]; then
    echo -e "${RED}Error: Thoughts not initialized for this repository.${NC}"
    exit 1
fi

# Load config
CONFIG=$(load_thoughts_config)
if [[ -z "$CONFIG" ]]; then
    echo -e "${RED}Error: Thoughts configuration not found.${NC}"
    exit 1
fi

THOUGHTS_REPO=$(echo "$CONFIG" | jq -r '.thoughtsRepo')
REPOS_DIR=$(echo "$CONFIG" | jq -r '.reposDir')
MAPPED_NAME=$(get_repo_mapping "$CURRENT_REPO")

if [[ -z "$MAPPED_NAME" ]] && [[ "$FORCE" != true ]]; then
    echo -e "${RED}Error: This repository is not in the thoughts configuration.${NC}"
    echo -e "${YELLOW}Use --force to remove the thoughts directory anyway.${NC}"
    exit 1
fi

echo -e "${BLUE}Removing thoughts setup from current repository...${NC}"

# Handle searchable directory
SEARCHABLE_DIR="${THOUGHTS_DIR}/searchable"
if [[ -d "$SEARCHABLE_DIR" ]]; then
    echo -e "${GRAY}Removing searchable directory...${NC}"
    chmod -R 755 "$SEARCHABLE_DIR" 2>/dev/null || true
    rm -rf "$SEARCHABLE_DIR"
fi

# Remove thoughts directory (symlinks only)
echo -e "${GRAY}Removing thoughts directory (symlinks only)...${NC}"
rm -rf "$THOUGHTS_DIR"

# Remove from config if mapped
if [[ -n "$MAPPED_NAME" ]]; then
    echo -e "${GRAY}Removing repository from thoughts configuration...${NC}"
    remove_repo_mapping "$CURRENT_REPO"
fi

echo -e "${GREEN}✅ Thoughts removed from repository${NC}"

# Provide info about what was done
if [[ -n "$MAPPED_NAME" ]]; then
    echo ""
    echo -e "${GRAY}Note: Your thoughts content remains safe in:${NC}"
    echo -e "${GRAY}  ${THOUGHTS_REPO}/${REPOS_DIR}/${MAPPED_NAME}${NC}"
    echo -e "${GRAY}Only the local symlinks and configuration were removed.${NC}"
fi
```

### Success Criteria:

#### Automated Verification:
- [x] Script file exists and is executable: `test -x ~/bin/thoughts-uninit.sh`
- [x] Shellcheck passes: `shellcheck ~/bin/thoughts-uninit.sh` (info-level findings only)
- [x] Script runs without syntax errors: `bash -n ~/bin/thoughts-uninit.sh`

#### Manual Verification:
- [ ] Run in initialized repo - thoughts directory removed
- [ ] Repo mapping removed from config
- [ ] Actual thoughts content preserved in thoughts repo
- [ ] `--force` flag works for unmapped repos

**Implementation Note**: After completing this phase and all automated verification passes, pause here for manual confirmation from the human that the manual testing was successful before proceeding to the next phase.

---

## Testing Strategy

### Unit Tests:
- Each script runs with `--help` without errors (if implemented)
- Scripts fail gracefully when config is missing
- Scripts fail gracefully when not in git repo

### Integration Tests:
1. Fresh init in new git repo
2. Sync creates searchable directory
3. Status shows correct info
4. Config displays and edits work
5. Uninit removes setup cleanly
6. Re-init works after uninit

### Manual Testing Steps:
1. Create a new test git repository
2. Run `thoughts-init.sh` - verify prompts and directory creation
3. Create a test file in `thoughts/{user}/test.md`
4. Run `thoughts-sync.sh` - verify searchable directory and git commit
5. Run `thoughts-status.sh` - verify output
6. Run `thoughts-config.sh` - verify display
7. Run `thoughts-config.sh --json` - verify JSON output
8. Run `thoughts-uninit.sh` - verify cleanup
9. Verify thoughts content still exists in thoughts repo

## Performance Considerations

- Searchable directory creation uses hard links (no disk space duplication)
- Git operations run in background for post-commit hook
- `find` operations use `-maxdepth` where appropriate

## Migration Notes

These scripts are fully compatible with the TypeScript implementation:
- Same config file location and format
- Same directory structure
- Same git hook format and version
- Can be used alongside or instead of `humanlayer thoughts` commands

## References

- Original research: `thoughts/shared/research/2025-12-25-thoughts-tool-architecture.md`
- TypeScript implementation: `hlyr/src/commands/thoughts/`
- Config implementation: `hlyr/src/thoughtsConfig.ts`
