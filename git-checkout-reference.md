# Git Checkout Reference Guide

## Overview
`git checkout` switches between branches, restores files, or creates new branches. It's one of the most versatile Git commands for navigation and file management.

## Basic Syntax
```bash
git checkout [options] [branch-or-commit] [file-paths]
```

**Note:** Git 2.23+ introduced `git switch` and `git restore` as more focused alternatives to some `git checkout` functions.

## Common Use Cases

### 1. Switch Branches
```bash
git checkout main                    # Switch to main branch
git checkout feature-login           # Switch to feature branch
git checkout -                       # Switch to previous branch
```

### 2. Create and Switch to New Branch
```bash
git checkout -b new-feature          # Create and switch to new branch
git checkout -b hotfix main          # Create branch from main and switch
```

### 3. Restore Files
```bash
git checkout -- filename.txt        # Restore file from last commit
git checkout HEAD~1 -- filename.txt # Restore file from previous commit
git checkout .                       # Restore all files in current directory
```

### 4. Navigate to Specific Commit
```bash
git checkout abc1234                 # Switch to specific commit (detached HEAD)
git checkout HEAD~1                  # Go to previous commit
git checkout main~3                  # Go 3 commits back from main
```

## Important Options

| Option | Description |
|--------|-------------|
| `-b` | Create new branch and switch to it |
| `-B` | Create/reset branch and switch to it |
| `-t` | Set up tracking when creating branch |
| `--` | Separate paths from references |
| `-f` | Force checkout (discard local changes) |
| `--ours` | Choose our version during merge conflicts |
| `--theirs` | Choose their version during merge conflicts |

## Branch Operations

### Switch Between Branches
```bash
git checkout main                    # Switch to main
git checkout develop                 # Switch to develop
git checkout -                       # Switch to previous branch
```

### Create New Branch
```bash
git checkout -b feature-auth         # Create from current branch
git checkout -b feature-auth main    # Create from main branch
git checkout -b feature-auth abc1234 # Create from specific commit
```

### Create Branch with Tracking
```bash
git checkout -b feature-auth origin/feature-auth    # Track remote branch
git checkout --track origin/feature-auth            # Alternative syntax
```

### Force Branch Creation
```bash
git checkout -B feature-auth         # Create or reset branch
```

## File and Directory Operations

### Restore Specific Files
```bash
git checkout -- file1.txt           # Restore one file
git checkout -- file1.txt file2.py  # Restore multiple files
git checkout -- .                   # Restore all files in current directory
git checkout -- src/                # Restore all files in directory
```

### Restore from Specific Commit
```bash
git checkout HEAD -- filename.txt   # From last commit
git checkout HEAD~1 -- filename.txt # From previous commit
git checkout abc1234 -- filename.txt # From specific commit
git checkout main -- filename.txt   # From main branch
```

### Restore File to Specific Version
```bash
git checkout v1.0 -- config.json    # Get file from tag v1.0
git checkout origin/main -- file.txt # Get file from remote main
```

## Working with Commits

### Detached HEAD State
```bash
git checkout abc1234                 # Enter detached HEAD state
```
**What this means:**
- You're no longer on a branch
- Changes made here need to be saved to a branch
- Useful for exploring history

### Exit Detached HEAD
```bash
git checkout main                    # Return to branch
git checkout -b new-branch           # Create branch from current commit
```

### Explore Historical States
```bash
git checkout HEAD~5                  # Go 5 commits back
git checkout main@{2.days.ago}      # Go to main state 2 days ago
git checkout main@{2023-01-01}      # Go to main state on specific date
```

## Merge Conflict Resolution

### During Merge Conflicts
```bash
git checkout --ours filename.txt    # Keep our version
git checkout --theirs filename.txt  # Keep their version
git checkout --merge filename.txt   # Show conflict markers again
```

### Checking Out Specific Versions
```bash
git checkout HEAD -- filename.txt   # Reset to HEAD version
git checkout MERGE_HEAD -- filename.txt # Use incoming version
```

## Advanced Checkout Operations

### Checkout Parts of Other Branches
```bash
git checkout feature-branch -- src/  # Get src/ directory from feature-branch
git checkout main -- package.json    # Get package.json from main
```

### Checkout with Pathspec
```bash
git checkout HEAD -- '*.py'          # Restore all Python files
git checkout main -- 'src/**/*.js'   # Get all JS files from src/
```

### Sparse Checkout
```bash
git config core.sparseCheckout true
echo "src/" > .git/info/sparse-checkout
git checkout main                     # Only checkout src/ directory
```

## Safety and Error Prevention

### Check Status Before Checkout
```bash
git status                           # Check for uncommitted changes
git checkout main                    # Safe if working directory is clean
```

### Force Checkout (Dangerous)
```bash
git checkout -f main                 # Force switch, discard local changes
```

### Stash Before Checkout
```bash
git stash                            # Save current changes
git checkout other-branch            # Switch branches
git stash pop                        # Restore changes later
```

## Modern Alternatives (Git 2.23+)

### Using git switch (for branches)
```bash
git switch main                      # Instead of: git checkout main
git switch -c new-feature            # Instead of: git checkout -b new-feature
git switch -                         # Instead of: git checkout -
```

### Using git restore (for files)
```bash
git restore filename.txt             # Instead of: git checkout -- filename.txt
git restore --source=HEAD~1 file.txt # Instead of: git checkout HEAD~1 -- file.txt
git restore --staged filename.txt   # Unstage file
```

## Common Workflows

### Feature Development
```bash
git checkout main                    # Start from main
git pull origin main                 # Get latest changes
git checkout -b feature-new-ui       # Create feature branch
# ... make changes ...
git add .
git commit -m "Implement new UI"
git checkout main                    # Switch back to main
git merge feature-new-ui             # Merge feature
```

### Hotfix Workflow
```bash
git checkout main                    # Start from main
git checkout -b hotfix-critical      # Create hotfix branch
# ... fix bug ...
git add .
git commit -m "Fix critical bug"
git checkout main                    # Switch to main
git merge hotfix-critical            # Apply hotfix
git checkout develop                 # Switch to develop
git merge hotfix-critical            # Apply to develop too
```

### Exploring History
```bash
git log --oneline                    # See commit history
git checkout abc1234                 # Go to specific commit
# ... explore code at that point ...
git checkout main                    # Return to main
```

## Troubleshooting Checkout Issues

### Uncommitted Changes Block Checkout
```bash
# Option 1: Commit changes
git add .
git commit -m "WIP: save current work"
git checkout other-branch

# Option 2: Stash changes
git stash
git checkout other-branch
git stash pop                        # Restore later

# Option 3: Force checkout (loses changes)
git checkout -f other-branch
```

### File Conflicts During Checkout
```bash
# See which files conflict
git status

# Choose resolution strategy
git checkout --ours conflicted-file.txt
git checkout --theirs conflicted-file.txt
```

### Detached HEAD Warning
```bash
# You're in detached HEAD state
git checkout -b temp-branch          # Save work to new branch
git checkout main                    # Return to main
git merge temp-branch                # Merge work if needed
```

### Branch Doesn't Exist
```bash
git branch -a                        # List all branches
git fetch origin                     # Update remote references
git checkout -b local-branch origin/remote-branch  # Create from remote
```

## Best Practices

1. **Check status first:** Always run `git status` before checkout
2. **Commit or stash:** Save changes before switching branches
3. **Use descriptive branch names:** Makes checkout easier
4. **Prefer modern commands:** Use `git switch` and `git restore` when available
5. **Be careful with file paths:** Use `--` to separate paths from references

### Safe Checkout Workflow
```bash
git status                           # Check current state
git add .                            # Stage changes if needed
git commit -m "Save work"            # Or git stash
git checkout target-branch           # Safe to switch now
```

## Performance Considerations

### Large Repositories
```bash
git checkout --sparse                # Use sparse checkout for large repos
git config core.preloadindex true   # Speed up index operations
```

### Network Operations
```bash
git fetch origin                     # Update remote refs first
git checkout origin/branch-name      # Then checkout remote branch
```

## Related Commands
- `git switch` - Modern branch switching
- `git restore` - Modern file restoration
- `git branch` - Create and manage branches
- `git merge` - Merge branches
- `git stash` - Temporarily save changes
