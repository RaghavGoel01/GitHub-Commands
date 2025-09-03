# Git Stash Reference Guide

## Overview
`git stash` temporarily saves uncommitted changes in your working directory and index, allowing you to work on something else and then come back and re-apply them later.

## Basic Syntax
```bash
git stash [push] [options] [pathspec]
```

## Common Use Cases

### 1. Basic Stash Operations
```bash
git stash                            # Stash current changes
git stash pop                        # Apply and remove latest stash
git stash apply                      # Apply latest stash (keep in stash list)
git stash drop                       # Delete latest stash
```

### 2. Stash with Message
```bash
git stash push -m "Work in progress on user authentication"
git stash save "WIP: fixing payment bug"  # Deprecated but still works
```

### 3. List and Manage Stashes
```bash
git stash list                       # Show all stashes
git stash show                       # Show changes in latest stash
git stash show stash@{1}            # Show specific stash
```

### 4. Stash Specific Files
```bash
git stash push -- filename.txt      # Stash only specific file
git stash push -m "Config changes" -- config/  # Stash directory
```

## Important Options

| Option | Description |
|--------|-------------|
| `-m <message>` | Add message to stash |
| `-u` or `--include-untracked` | Include untracked files |
| `-a` or `--all` | Include untracked and ignored files |
| `-k` or `--keep-index` | Keep staged changes in index |
| `-p` or `--patch` | Interactively choose hunks to stash |
| `--pathspec` | Stash only matching files |

## Stash Operations

### Creating Stashes
```bash
git stash                            # Stash tracked files
git stash -u                         # Include untracked files
git stash -a                         # Include all files (even ignored)
git stash -k                         # Keep staged changes in index
```

### Applying Stashes
```bash
git stash apply                      # Apply latest stash
git stash apply stash@{2}           # Apply specific stash
git stash pop                        # Apply and remove latest stash
git stash pop stash@{1}             # Apply and remove specific stash
```

### Managing Stash List
```bash
git stash list                       # List all stashes
git stash show                       # Show summary of latest stash
git stash show -p                    # Show full diff of latest stash
git stash show stash@{1} -p         # Show full diff of specific stash
```

### Removing Stashes
```bash
git stash drop                       # Remove latest stash
git stash drop stash@{1}            # Remove specific stash
git stash clear                      # Remove all stashes
```

## Advanced Stash Operations

### Interactive Stashing
```bash
git stash -p                         # Choose which hunks to stash
```
Interactive options:
- `y` - Stash this hunk
- `n` - Don't stash this hunk
- `q` - Quit (don't stash remaining hunks)
- `a` - Stash this and remaining hunks
- `d` - Don't stash this or remaining hunks
- `s` - Split hunk into smaller pieces

### Stash with Keep Index
```bash
git add file1.txt                    # Stage some changes
git stash -k                         # Stash unstaged, keep staged
```

### Stash Untracked Files
```bash
git stash -u                         # Include new files not yet tracked
git stash -a                         # Include ignored files too
```

### Create Named Stashes
```bash
git stash push -m "Before refactoring user service"
git stash push -m "Experimental feature attempt"
```

## Working with Specific Stashes

### Stash Identification
```bash
git stash list
# Output:
# stash@{0}: WIP on main: abc1234 Latest commit
# stash@{1}: On feature-auth: def5678 Work in progress
# stash@{2}: WIP on main: ghi9012 Bug fix attempt
```

### Apply Specific Stash
```bash
git stash apply stash@{1}           # Apply second stash
git stash show stash@{2} -p         # Preview third stash
```

### Stash to Branch
```bash
git stash branch new-feature stash@{1}  # Create branch from stash
```
This command:
1. Creates new branch from commit where stash was created
2. Checks out new branch
3. Applies stash to new branch
4. Removes stash if successful

## Stash Conflicts

### When Stash Apply Conflicts
```bash
git stash apply
# If conflicts occur:
# 1. Resolve conflicts manually
# 2. Add resolved files
git add .
# 3. Stash is automatically marked as applied
```

### Abort Stash Apply
```bash
git reset --hard HEAD               # Undo stash application
git checkout .                      # Discard working directory changes
```

## Common Stash Workflows

### Quick Branch Switch
```bash
# Working on feature, need to fix urgent bug
git stash -u -m "WIP: new feature progress"
git checkout main
git checkout -b hotfix-urgent
# ... fix bug ...
git checkout feature-branch
git stash pop                       # Resume work
```

### Temporary Experiment
```bash
# Save current work before trying something
git stash push -m "Stable version before experiment"
# ... try experimental changes ...
# If experiment fails:
git stash                           # Stash experiment
git stash apply stash@{1}           # Restore stable version
git stash drop stash@{0}            # Remove failed experiment
```

### Pull with Uncommitted Changes
```bash
# Need to pull but have uncommitted changes
git stash                           # Save changes
git pull origin main                # Update branch
git stash pop                       # Restore changes
# Resolve any conflicts if they occur
```

### Code Review Preparation
```bash
# Separate committed work from work-in-progress
git add completed-feature.py       # Stage completed work
git stash -k -m "WIP: incomplete parts"  # Stash WIP, keep staged
git commit -m "Complete feature implementation"
git stash pop                       # Continue with WIP
```

## Stash Inspection

### View Stash Contents
```bash
git stash show                      # Summary of changes
git stash show -p                   # Full diff
git stash show --name-only          # Only file names
git stash show --stat               # File statistics
```

### Compare Stashes
```bash
git stash show stash@{0} -p         # Show latest stash
git stash show stash@{1} -p         # Show previous stash
git diff stash@{0} stash@{1}        # Compare two stashes
```

### Search Stash Content
```bash
git stash list --grep="feature"     # Find stashes by message
git stash show -p | grep "function" # Search within stash content
```

## Advanced Stash Management

### Partial File Stashing
```bash
git stash push -- file1.txt file2.py    # Stash specific files
git stash push -- src/                   # Stash entire directory
git stash push -- "*.js"                # Stash by pattern
```

### Stash Metadata
```bash
git log --oneline --graph stash@{0}     # Show stash commit graph
git show stash@{0}^1                    # Show parent commit
git show stash@{0}^2                    # Show index state (if exists)
```

### Export/Import Stashes
```bash
# Create patch from stash
git stash show -p stash@{0} > my-stash.patch

# Apply patch later
git apply my-stash.patch
```

## Troubleshooting Stash Issues

### Stash Apply Fails
```bash
# Check what would conflict
git stash show -p                   # Preview changes
git status                          # Check current state

# Force apply with conflicts
git stash apply                     # Will mark conflicts
# Resolve conflicts manually
```

### Lost Stash
```bash
git fsck --unreachable | grep commit | cut -d\  -f3 | xargs git show --summary
# Look through unreachable commits to find lost stash
```

### Stash Performance Issues
```bash
git config stash.showPatch false    # Don't show patch in stash list
git stash clear                     # Remove old stashes
```

### Large Stashes
```bash
git stash -u                        # Make sure to include untracked files
git stash show --stat               # Check what's taking space
```

## Best Practices

1. **Use descriptive messages:** Always include meaningful stash messages
2. **Clean up regularly:** Remove stashes you no longer need
3. **Don't keep stashes too long:** Apply or create branches for long-term storage
4. **Include untracked files:** Use `-u` when you have new files
5. **Preview before applying:** Use `git stash show -p` to preview changes

### Stash Naming Convention
```bash
git stash push -m "feature/auth: WIP login validation"
git stash push -m "bugfix/payment: investigating timeout issue"
git stash push -m "refactor: before extracting service layer"
```

### Daily Stash Workflow
```bash
# End of day
git stash -u -m "EOD: $(date '+%Y-%m-%d') work progress"

# Start of day
git stash list                      # Check yesterday's work
git stash apply                     # Resume work
```

## Stash vs Other Commands

### Stash vs Commit
```bash
# Temporary storage - use stash
git stash -m "WIP: not ready for commit"

# Permanent storage - use commit
git commit -m "Complete feature implementation"
```

### Stash vs Branch
```bash
# Short-term storage - use stash
git stash -m "Quick experiment"

# Long-term storage - use branch
git checkout -b experiment-feature
git commit -m "Experimental approach"
```

## Related Commands
- `git add` - Stage changes before stashing
- `git reset` - Undo stash applications
- `git checkout` - Switch branches (reason to stash)
- `git commit` - Permanent alternative to stashing
- `git clean` - Remove untracked files (alternative to stash -u)
