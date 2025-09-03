# Git Pull Reference Guide

## Overview
`git pull` fetches changes from a remote repository and merges them into the current branch. It's essentially `git fetch` followed by `git merge`.

## Basic Syntax
```bash
git pull [remote] [branch]
```

## Common Use Cases

### 1. Pull from Default Remote
```bash
git pull                             # Pull current branch from its upstream
git pull origin                      # Pull from origin remote
git pull origin main                 # Pull main branch from origin
```

### 2. Pull with Rebase
```bash
git pull --rebase                    # Rebase instead of merge
git pull --rebase origin main        # Rebase current branch onto origin/main
```

### 3. Pull All Branches
```bash
git pull --all                       # Fetch all remotes (but only merge current)
```

### 4. Pull from Different Remote
```bash
git pull upstream main               # Pull from upstream remote
```

## Important Options

| Option | Description |
|--------|-------------|
| `--rebase` | Rebase local commits on top of remote changes |
| `--no-rebase` | Use merge instead of rebase (default) |
| `--ff-only` | Only fast-forward, fail if merge required |
| `--no-ff` | Always create merge commit |
| `--all` | Fetch from all remotes |
| `--tags` | Also fetch tags |
| `--depth <n>` | Limit depth for shallow repositories |

## Pull vs Fetch + Merge

### What git pull does
```bash
git pull origin main
# Equivalent to:
git fetch origin main
git merge origin/main
```

### Manual approach (more control)
```bash
git fetch origin                     # Download changes
git log origin/main..main            # See what you have that remote doesn't
git log main..origin/main            # See what remote has that you don't
git merge origin/main                # Merge when ready
```

## Pull Strategies

### Merge Strategy (Default)
```bash
git pull origin main
```
- Creates merge commit if there are local commits
- Preserves commit history
- Shows both local and remote development paths

### Rebase Strategy
```bash
git pull --rebase origin main
```
- Replays local commits on top of remote commits
- Creates linear history
- Avoids merge commits

### Fast-Forward Only
```bash
git pull --ff-only origin main
```
- Only succeeds if local branch can be fast-forwarded
- Fails if local commits would require a merge
- Keeps history clean and linear

## Configuring Pull Behavior

### Set Default Pull Strategy
```bash
git config pull.rebase true         # Always rebase on pull
git config pull.rebase false        # Always merge on pull
git config pull.ff only             # Only fast-forward
```

### Set for Specific Repository
```bash
git config --local pull.rebase true
```

### Set Globally
```bash
git config --global pull.rebase true
```

## Working with Multiple Remotes

### Pull from Upstream
```bash
git remote add upstream https://github.com/original/repo.git
git pull upstream main               # Pull from original repository
```

### Pull from Fork
```bash
git remote add fork https://github.com/your-username/repo.git
git pull fork feature-branch         # Pull from your fork
```

### Check Remote Configuration
```bash
git remote -v                        # Show all remotes
git remote show origin               # Show detailed remote info
```

## Handling Pull Conflicts

### Merge Conflicts During Pull
```bash
git pull origin main
# If conflicts occur:
# 1. Fix conflicts in files
# 2. Stage resolved files
git add .
git commit                           # Complete the merge
```

### Rebase Conflicts During Pull
```bash
git pull --rebase origin main
# If conflicts occur:
# 1. Fix conflicts in files
# 2. Stage resolved files
git add .
git rebase --continue                # Continue rebase
```

### Abort Conflicted Pull
```bash
git merge --abort                    # Abort merge
git rebase --abort                   # Abort rebase
```

## Advanced Pull Operations

### Pull Specific Commits
```bash
git pull origin main~5               # Pull up to 5 commits back
```

### Pull with Custom Merge Message
```bash
git pull --no-ff -m "Merge remote changes" origin main
```

### Pull and Squash
```bash
git pull --squash origin feature-branch    # Squash all commits into one
```

### Shallow Pull
```bash
git pull --depth 1 origin main             # Only fetch recent history
```

## Pull in Different Scenarios

### Working on Feature Branch
```bash
git checkout feature-auth
git pull origin feature-auth         # Update feature branch
# Or keep feature branch up to date with main:
git pull origin main                 # Merge main into feature
```

### Syncing Fork with Upstream
```bash
git checkout main
git pull upstream main               # Get upstream changes
git push origin main                 # Update your fork
```

### Collaborative Development
```bash
# Before starting work
git pull origin main                 # Get latest changes
git checkout -b new-feature

# During development (keep up to date)
git checkout main
git pull origin main
git checkout new-feature
git merge main                       # Or: git rebase main
```

## Pull with Tags

### Pull and Fetch Tags
```bash
git pull --tags origin main         # Also fetch all tags
```

### Check if Tags Need Updating
```bash
git fetch --dry-run --tags          # See what tags would be fetched
```

## Common Pull Workflows

### Daily Development Sync
```bash
git checkout main
git pull origin main                 # Get latest main
git checkout feature-branch
git pull origin feature-branch       # Update feature branch
# Optional: merge main into feature to stay current
git merge main
```

### Release Branch Workflow
```bash
# Update main
git checkout main
git pull origin main

# Update develop
git checkout develop
git pull origin develop

# Create release branch
git checkout -b release-v2.0 develop
```

### Hotfix Workflow
```bash
# Start from latest main
git checkout main
git pull origin main
git checkout -b hotfix-critical

# After fix, update main again before merging
git checkout main
git pull origin main
git merge hotfix-critical
```

## Troubleshooting Pull Issues

### Pull Rejected (Non-Fast-Forward)
```bash
# When pull fails due to divergent branches
git pull --rebase origin main       # Try rebase instead
# Or:
git fetch origin
git merge origin/main                # Manual merge
```

### Authentication Issues
```bash
# Update credentials
git config credential.helper store
git pull origin main                 # Will prompt for credentials
```

### Large Repository Performance
```bash
git config core.preloadindex true   # Speed up operations
git pull --depth 50 origin main     # Limit history depth
```

### Network Issues
```bash
git config http.lowSpeedLimit 1000
git config http.lowSpeedTime 300    # Adjust timeout settings
git pull origin main
```

## Pull vs Other Commands

### Pull vs Fetch
```bash
git fetch origin                     # Only downloads, doesn't merge
git pull origin                      # Downloads and merges
```

### Pull vs Clone
```bash
git clone <url>                      # Initial repository copy
git pull                             # Update existing repository
```

### Pull vs Merge
```bash
git fetch origin
git merge origin/main                # Manual fetch + merge
git pull origin main                 # Automatic fetch + merge
```

## Best Practices

1. **Pull before push:** Always get latest changes before pushing
2. **Choose strategy consistently:** Decide between merge and rebase strategies
3. **Pull frequently:** Regular pulls reduce conflict complexity
4. **Check status first:** Ensure working directory is clean
5. **Review changes:** Use `git log` to see what was pulled

### Safe Pull Workflow
```bash
git status                           # Check for uncommitted changes
git stash                            # Stash changes if needed
git pull origin main                 # Pull latest changes
git stash pop                        # Restore stashed changes
```

### Branch-Specific Configuration
```bash
# Set up tracking for easier pulls
git branch --set-upstream-to=origin/main main
git pull                             # No need to specify remote/branch
```

## Pull Hooks

### Post-Merge Hook
```bash
# Create .git/hooks/post-merge script
#!/bin/sh
echo "Repository updated. Running setup..."
npm install                          # Update dependencies
```

### Pre-Merge Hook
```bash
# Create .git/hooks/pre-merge-commit script
#!/bin/sh
echo "Running tests before merge..."
npm test || exit 1
```

## Related Commands
- `git fetch` - Download without merging
- `git merge` - Merge branches
- `git rebase` - Rebase commits
- `git push` - Upload changes to remote
- `git remote` - Manage remote repositories
