# Git Branch Reference Guide

## Overview
`git branch` is used to create, list, rename, and delete branches. Branches allow you to work on different features or experiments in isolation.

## Basic Syntax
```bash
git branch [options] [branch-name]
```

## Common Use Cases

### 1. List Branches
```bash
git branch                    # List local branches
git branch -a                 # List all branches (local and remote)
git branch -r                 # List only remote branches
```

### 2. Create New Branch
```bash
git branch feature-login      # Create branch (stays on current branch)
git checkout -b feature-login # Create and switch to branch
git switch -c feature-login   # Create and switch to branch (newer syntax)
```

### 3. Switch Branches
```bash
git checkout main             # Switch to main branch
git switch main               # Switch to main branch (newer syntax)
git checkout feature-login    # Switch to feature branch
```

### 4. Delete Branches
```bash
git branch -d feature-login   # Delete merged branch (safe)
git branch -D feature-login   # Force delete branch (unsafe)
```

## Important Options

| Option | Description |
|--------|-------------|
| `-a` | List all branches (local and remote) |
| `-r` | List only remote branches |
| `-d` | Delete merged branch |
| `-D` | Force delete branch |
| `-m` | Rename current branch |
| `-c` | Create new branch |
| `-v` | Show last commit on each branch |
| `--merged` | Show branches merged into current branch |
| `--no-merged` | Show branches not merged into current branch |

## Understanding Branch Output

### Local Branches
```bash
$ git branch
* main
  feature-login
  bugfix-payment
```
- `*` indicates current branch
- Other branches are listed without marker

### All Branches
```bash
$ git branch -a
* main
  feature-login
  remotes/origin/main
  remotes/origin/feature-auth
  remotes/origin/develop
```
- `remotes/origin/` prefixes indicate remote branches

### Verbose Output
```bash
$ git branch -v
* main          a1b2c3d Fix critical security issue
  feature-login f4e5d6c Add login form validation
  bugfix-payment 7g8h9i0 Fix payment processing bug
```

## Branch Creation Strategies

### Create from Current Branch
```bash
git branch new-feature        # Creates from current commit
```

### Create from Specific Commit
```bash
git branch new-feature abc1234
```

### Create from Another Branch
```bash
git branch new-feature main   # Create from main branch
```

### Create from Remote Branch
```bash
git branch feature-auth origin/feature-auth
git checkout -b feature-auth origin/feature-auth  # Create and switch
```

## Working with Remote Branches

### Track Remote Branch
```bash
git branch --track feature-auth origin/feature-auth
git checkout -b feature-auth origin/feature-auth    # Create and track
```

### Set Upstream for Existing Branch
```bash
git branch --set-upstream-to=origin/main main
git branch -u origin/feature-auth feature-auth
```

### Push New Branch to Remote
```bash
git checkout feature-login
git push -u origin feature-login    # Push and set upstream
```

### Delete Remote Branch
```bash
git push origin --delete feature-login
git push origin :feature-login       # Alternative syntax
```

## Branch Management

### Rename Branches
```bash
git branch -m old-name new-name      # Rename branch
git branch -m new-name               # Rename current branch
```

### Show Branch Information
```bash
git branch -v                        # Show last commit
git branch -vv                       # Show tracking information
git branch --merged                  # Show merged branches
git branch --no-merged               # Show unmerged branches
```

### Clean Up Branches
```bash
git branch --merged | grep -v main | xargs git branch -d    # Delete merged branches
git remote prune origin                                      # Remove stale remote references
```

## Advanced Branch Operations

### Create Orphan Branch
```bash
git checkout --orphan new-root       # Branch with no parent commits
```

### Show Branches Containing Commit
```bash
git branch --contains abc1234        # Which branches contain this commit
```

### Show Branches Not Containing Commit
```bash
git branch --no-contains abc1234     # Which branches don't contain this commit
```

### Sort Branches
```bash
git branch --sort=-committerdate     # Sort by commit date (newest first)
git branch --sort=committerdate      # Sort by commit date (oldest first)
```

## Common Branch Workflows

### Feature Branch Workflow
```bash
# Start new feature
git checkout main
git pull origin main
git checkout -b feature-new-ui

# Work on feature
git add .
git commit -m "Implement new UI components"

# Push feature branch
git push -u origin feature-new-ui

# When done, merge back
git checkout main
git merge feature-new-ui
git branch -d feature-new-ui
git push origin --delete feature-new-ui
```

### Hotfix Workflow
```bash
# Create hotfix from main
git checkout main
git checkout -b hotfix-critical-bug

# Fix the bug
git add .
git commit -m "Fix critical security vulnerability"

# Merge back to main
git checkout main
git merge hotfix-critical-bug
git tag -a v1.0.1 -m "Hotfix release"

# Clean up
git branch -d hotfix-critical-bug
```

### Release Branch Workflow
```bash
# Create release branch
git checkout develop
git checkout -b release-v2.0

# Final preparations
git commit -m "Bump version to 2.0.0"

# Merge to main
git checkout main
git merge release-v2.0
git tag -a v2.0.0 -m "Release version 2.0.0"

# Merge back to develop
git checkout develop
git merge release-v2.0

# Clean up
git branch -d release-v2.0
```

## Branch Protection and Policies

### Check Branch Protection Status
```bash
git ls-remote --heads origin         # List remote branches
git show-branch -a                   # Show branch relationships
```

### Working with Protected Branches
```bash
# Can't push directly to protected main
git checkout -b feature-from-main
# Make changes
git push origin feature-from-main
# Create pull request instead of direct merge
```

## Troubleshooting Branch Issues

### Can't Delete Branch
```bash
# If branch is not merged
git branch -D branch-name            # Force delete

# If you're on the branch
git checkout main                    # Switch away first
git branch -d branch-name
```

### Lost Branch Reference
```bash
git reflog                           # Find lost commits
git checkout -b recovered-branch abc1234  # Recreate from reflog
```

### Branch Tracking Issues
```bash
git branch -vv                       # Check tracking status
git branch --set-upstream-to=origin/main main  # Fix tracking
```

### Sync with Remote
```bash
git fetch origin                     # Update remote references
git remote prune origin              # Remove deleted remote branches
```

## Best Practices

1. **Use descriptive names:** `feature/user-authentication` not `branch1`
2. **Keep branches focused:** One feature/fix per branch
3. **Regular cleanup:** Delete merged branches regularly
4. **Sync frequently:** Keep branches up to date with main
5. **Use prefixes:** `feature/`, `bugfix/`, `hotfix/`, `release/`

### Branch Naming Conventions
```bash
feature/user-login                   # New features
bugfix/payment-error                 # Bug fixes
hotfix/security-patch                # Critical fixes
release/v2.0                         # Release preparation
experiment/new-architecture          # Experimental work
```

## Integration with Other Commands

### Branch + Log
```bash
git log --oneline --graph --all      # See all branch history
git log main..feature-branch         # Commits unique to feature branch
```

### Branch + Diff
```bash
git diff main..feature-branch        # See all changes in feature branch
git diff main...feature-branch       # See changes since branch point
```

### Branch + Merge
```bash
git checkout main
git merge feature-branch             # Merge feature into main
git branch -d feature-branch         # Clean up after merge
```

## Related Commands
- `git checkout` / `git switch` - Switch between branches
- `git merge` - Merge branches together
- `git rebase` - Rebase branch onto another
- `git log` - View branch history
- `git remote` - Manage remote repositories
