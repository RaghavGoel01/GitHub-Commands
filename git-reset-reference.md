# Git Reset Reference Guide

## Overview
`git reset` moves the current branch pointer and optionally modifies the staging area and working directory. It's used to undo changes, unstage files, or move to previous commits.

## Basic Syntax
```bash
git reset [options] [commit] [paths]
```

## Reset Modes

### 1. Soft Reset (--soft)
```bash
git reset --soft HEAD~1              # Move HEAD, keep staging and working directory
```
**What it does:** Only moves the branch pointer, keeps all changes staged.

### 2. Mixed Reset (default)
```bash
git reset HEAD~1                     # Move HEAD, reset staging, keep working directory
git reset --mixed HEAD~1             # Explicit mixed mode
```
**What it does:** Moves branch pointer and resets staging area, keeps working directory.

### 3. Hard Reset (--hard)
```bash
git reset --hard HEAD~1              # Move HEAD, reset staging and working directory
```
**What it does:** Moves branch pointer, resets staging area AND working directory. **DESTRUCTIVE!**

## Common Use Cases

### 1. Unstage Files
```bash
git reset filename.txt               # Unstage specific file
git reset                           # Unstage all staged files
git reset HEAD filename.txt         # Explicitly specify HEAD
```

### 2. Undo Last Commit (Keep Changes)
```bash
git reset --soft HEAD~1             # Undo commit, keep changes staged
git reset HEAD~1                    # Undo commit, unstage changes
```

### 3. Completely Undo Commits
```bash
git reset --hard HEAD~1             # Undo last commit completely
git reset --hard abc1234            # Reset to specific commit
```

### 4. Reset to Remote State
```bash
git reset --hard origin/main        # Match exactly with remote main
```

## Important Options

| Option | Description |
|--------|-------------|
| `--soft` | Only move HEAD pointer |
| `--mixed` | Move HEAD and reset index (default) |
| `--hard` | Move HEAD, reset index and working directory |
| `--merge` | Reset but preserve uncommitted changes |
| `--keep` | Reset but keep local changes |
| `-p` or `--patch` | Interactively reset hunks |

## Understanding Reset Targets

### Relative References
```bash
git reset HEAD~1                    # Go back 1 commit
git reset HEAD~3                    # Go back 3 commits
git reset HEAD^^                    # Go back 2 commits (alternative syntax)
```

### Absolute References
```bash
git reset abc1234                   # Reset to specific commit hash
git reset main                      # Reset to main branch tip
git reset origin/main               # Reset to remote main
git reset v1.0                      # Reset to tag v1.0
```

### Branch References
```bash
git reset feature-branch            # Reset to tip of feature-branch
git reset main~5                    # Reset to 5 commits before main tip
```

## File-Specific Reset

### Unstage Specific Files
```bash
git reset filename.txt              # Unstage specific file
git reset -- src/                   # Unstage directory
git reset HEAD -- *.py              # Unstage all Python files
```

### Reset Files to Specific Version
```bash
git reset HEAD~1 -- filename.txt   # Reset file to previous commit
git reset abc1234 -- config.json   # Reset file to specific commit
```

## Interactive Reset

### Patch Mode Reset
```bash
git reset -p                        # Interactively choose what to unstage
git reset -p HEAD~1                 # Interactively reset to previous commit
```

Interactive options:
- `y` - Reset this hunk
- `n` - Don't reset this hunk
- `q` - Quit
- `a` - Reset this and remaining hunks
- `d` - Don't reset this or remaining hunks
- `s` - Split hunk into smaller pieces

## Advanced Reset Operations

### Reset with Merge
```bash
git reset --merge HEAD~1            # Reset but try to preserve uncommitted changes
```

### Reset with Keep
```bash
git reset --keep HEAD~1             # Reset but abort if working directory changes would be lost
```

### Reset Specific Paths
```bash
git reset HEAD~2 -- src/main.py     # Reset specific file to 2 commits ago
git reset origin/main -- config/    # Reset directory to match remote
```

## Common Reset Scenarios

### Undo Last Commit, Keep Changes
```bash
# Made commit too early, want to add more changes
git reset --soft HEAD~1             # Undo commit, keep changes staged
# Add more changes
git add additional-file.txt
git commit -m "Complete feature with all changes"
```

### Undo Last Commit, Unstage Changes
```bash
# Want to redo commit with different organization
git reset HEAD~1                    # Undo commit, unstage all changes
git add file1.txt                   # Selectively stage
git commit -m "Part 1: Core functionality"
git add file2.txt
git commit -m "Part 2: Helper functions"
```

### Completely Remove Recent Commits
```bash
# Commits contain sensitive information or are completely wrong
git reset --hard HEAD~3             # Remove last 3 commits completely
```
**WARNING:** This permanently deletes commits and changes!

### Fix Messy History
```bash
# Multiple small commits that should be one
git reset --soft HEAD~5             # Keep all changes, undo 5 commits
git commit -m "Implement complete feature"
```

### Sync with Remote After Force Push
```bash
# Remote was force-pushed, need to match exactly
git fetch origin
git reset --hard origin/main        # Match remote exactly
```

## Reset vs Other Commands

### Reset vs Revert
```bash
# Reset changes history (dangerous if pushed)
git reset --hard HEAD~1

# Revert creates new commit undoing changes (safe for shared branches)
git revert HEAD
```

### Reset vs Checkout
```bash
# Reset moves branch pointer
git reset --hard abc1234            # Branch now points to abc1234

# Checkout moves HEAD but not branch
git checkout abc1234                # Detached HEAD state
```

### Reset vs Restore (Git 2.23+)
```bash
# Old way: reset for unstaging
git reset filename.txt

# New way: restore for unstaging
git restore --staged filename.txt

# Old way: reset for working directory
git reset --hard HEAD filename.txt

# New way: restore for working directory
git restore filename.txt
```

## Recovering from Reset

### Find Lost Commits with Reflog
```bash
git reflog                          # Show recent HEAD movements
git reset --hard HEAD@{5}          # Reset to previous state
```

### Recover Specific Commits
```bash
git reflog                          # Find lost commit hash
git cherry-pick abc1234             # Apply lost commit
git reset --hard abc1234            # Or reset to lost commit
```

### Create Branch from Lost Commit
```bash
git reflog                          # Find lost commit
git checkout -b recovery abc1234    # Create branch from lost commit
```

## Dangerous Reset Operations

### Hard Reset on Shared Branches
```bash
# DANGEROUS: Don't do this on pushed commits
git reset --hard HEAD~1             # Others will have divergent history
```

### Reset Without Backup
```bash
# SAFER: Create backup branch first
git branch backup-branch            # Create backup
git reset --hard HEAD~3             # Now safe to reset
```

### Force Push After Reset
```bash
# VERY DANGEROUS: Rewrites shared history
git reset --hard HEAD~1
git push --force origin main        # Can break others' work
```

## Best Practices

1. **Never reset shared commits:** Only reset commits that haven't been pushed
2. **Create backups:** Make backup branches before destructive resets
3. **Use reflog:** Know how to recover with `git reflog`
4. **Prefer revert for shared branches:** Use `git revert` instead of reset
5. **Check working directory:** Ensure no important uncommitted changes

### Safe Reset Workflow
```bash
git status                          # Check current state
git log --oneline -5                # See recent commits
git branch backup                   # Create backup branch
git reset --hard HEAD~2             # Now safe to reset
```

### Team-Safe Alternatives
```bash
# Instead of reset on shared branch
git revert HEAD                     # Create reverse commit
git revert HEAD~2..HEAD             # Revert range of commits

# Instead of hard reset
git checkout HEAD~1 -- .            # Reset working directory only
git commit -m "Revert to previous state"
```

## Reset in Different Workflows

### Feature Branch Development
```bash
# Clean up commits before merging
git reset --soft HEAD~3             # Combine last 3 commits
git commit -m "Complete feature: user authentication"
```

### Hotfix Workflow
```bash
# Undo incorrect hotfix
git reset --hard HEAD~1             # Remove bad hotfix
# Apply correct fix
git add corrected-fix.py
git commit -m "Proper hotfix for critical issue"
```

### Release Preparation
```bash
# Undo accidental version bump
git reset HEAD~1                    # Undo commit, keep changes
# Fix version number
git add version.txt
git commit -m "Correct version number for release"
```

## Troubleshooting Reset Issues

### Accidentally Reset Too Far
```bash
git reflog                          # Find where you were
git reset --hard HEAD@{2}          # Return to previous state
```

### Reset Didn't Work as Expected
```bash
git status                          # Check current state
git log --oneline -10               # Verify where you are
git reflog -10                      # See recent movements
```

### Working Directory Conflicts
```bash
# If reset --merge fails due to conflicts
git status                          # See what's conflicting
git add .                           # Stage resolution
git reset --continue               # Complete reset
```

### Lost Important Changes
```bash
git reflog                          # Find lost commits
git show abc1234                   # Verify it's the right commit
git cherry-pick abc1234            # Restore specific commit
```

## Related Commands
- `git revert` - Safe way to undo commits on shared branches
- `git checkout` - Move HEAD without changing branch pointer
- `git restore` - Modern alternative for file operations
- `git reflog` - View history of HEAD movements for recovery
- `git clean` - Remove untracked files (complements reset)
