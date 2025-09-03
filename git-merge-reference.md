# Git Merge Reference Guide

## Overview
`git merge` combines changes from different branches into the current branch. It integrates the history of one branch into another.

## Basic Syntax
```bash
git merge [options] <branch-name>
```

## Common Use Cases

### 1. Basic Merge
```bash
git checkout main
git merge feature-branch             # Merge feature-branch into main
```

### 2. Merge with Commit Message
```bash
git merge feature-branch -m "Merge feature: user authentication"
```

### 3. No Fast-Forward Merge
```bash
git merge --no-ff feature-branch     # Always create merge commit
```

### 4. Fast-Forward Only Merge
```bash
git merge --ff-only feature-branch   # Only merge if fast-forward possible
```

## Important Options

| Option | Description |
|--------|-------------|
| `--ff` | Fast-forward when possible (default) |
| `--no-ff` | Always create merge commit |
| `--ff-only` | Only fast-forward, fail otherwise |
| `--squash` | Squash all commits into one |
| `-m <message>` | Specify merge commit message |
| `--abort` | Cancel merge in progress |
| `--continue` | Continue after resolving conflicts |

## Types of Merges

### Fast-Forward Merge
```bash
# When target branch is directly ahead
git checkout main
git merge feature-branch
```
**Result:** No merge commit created, just moves pointer forward.

### Three-Way Merge
```bash
# When branches have diverged
git checkout main
git merge feature-branch
```
**Result:** Creates a merge commit with two parents.

### Squash Merge
```bash
git merge --squash feature-branch
git commit -m "Add complete feature"
```
**Result:** All commits from feature branch combined into one commit.

## Understanding Merge Strategies

### Recursive Strategy (Default)
```bash
git merge feature-branch             # Uses recursive strategy
```
- Good for most merges
- Handles complex merges well
- Creates clean merge commits

### Octopus Strategy
```bash
git merge branch1 branch2 branch3    # Merge multiple branches
```
- For merging more than two branches
- Only works without conflicts
- Creates one merge commit with multiple parents

### Ours Strategy
```bash
git merge -s ours feature-branch     # Keep only our changes
```
- Discards all changes from other branch
- Useful for marking branches as merged without taking changes

## Handling Merge Conflicts

### When Conflicts Occur
```bash
git merge feature-branch
# Conflict message appears
```

### Viewing Conflict Status
```bash
git status                           # See conflicted files
git diff                            # See conflict details
```

### Resolving Conflicts Manually
1. Open conflicted files
2. Look for conflict markers:
```
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> feature-branch
```
3. Edit to resolve conflicts
4. Remove conflict markers
5. Stage resolved files:
```bash
git add conflicted-file.txt
```
6. Complete merge:
```bash
git commit                           # Complete merge commit
```

### Using Merge Tools
```bash
git mergetool                        # Open configured merge tool
git mergetool --tool=vimdiff         # Use specific tool
```

### Conflict Resolution Options
```bash
git checkout --ours filename.txt    # Keep our version
git checkout --theirs filename.txt  # Keep their version
git add filename.txt                # Stage resolution
```

## Advanced Merge Operations

### Merge Specific Files
```bash
git checkout feature-branch -- file1.txt file2.txt
git commit -m "Merge specific files from feature-branch"
```

### Merge Single Commit (Cherry-Pick)
```bash
git cherry-pick abc1234              # Merge single commit
```

### Merge with Strategy Options
```bash
git merge -X ours feature-branch     # Prefer our changes in conflicts
git merge -X theirs feature-branch   # Prefer their changes in conflicts
git merge -X ignore-space-change feature-branch  # Ignore whitespace
```

### Merge Without Commit
```bash
git merge --no-commit feature-branch # Stage merge but don't commit
# Review changes
git commit -m "Merge after review"
```

## Common Merge Workflows

### Feature Branch Workflow
```bash
# Create feature branch
git checkout -b feature-auth main
# ... develop feature ...
git add .
git commit -m "Implement authentication"

# Merge back to main
git checkout main
git pull origin main                 # Get latest changes
git merge feature-auth
git push origin main
git branch -d feature-auth           # Clean up
```

### GitFlow Workflow
```bash
# Develop to main merge (release)
git checkout main
git pull origin main
git merge --no-ff develop
git tag -a v1.0 -m "Release 1.0"
git push origin main --tags

# Hotfix merge
git checkout main
git merge --no-ff hotfix-critical
git checkout develop
git merge --no-ff hotfix-critical    # Also merge to develop
```

### Integration Branch Workflow
```bash
# Merge multiple features
git checkout integration
git merge feature-auth
git merge feature-payment
git merge feature-ui
# Test integration
git checkout main
git merge integration
```

## Aborting and Undoing Merges

### Abort Merge in Progress
```bash
git merge --abort                    # Cancel current merge
```

### Undo Completed Merge
```bash
git reset --hard HEAD~1              # Undo last merge (dangerous)
git revert -m 1 HEAD                 # Create reverse merge commit (safe)
```

### Find Merge Commit to Undo
```bash
git log --merges --oneline           # Find merge commits
git revert -m 1 abc1234              # Revert specific merge
```

## Merge vs Rebase

### When to Use Merge
- Preserving complete history is important
- Working on shared branches
- Want to show when features were integrated
- Collaborating with team (safer)

### When to Use Rebase
- Want linear history
- Working on private feature branches
- Cleaning up commits before sharing
- Avoiding merge commit clutter

### Comparison Example
```bash
# Merge approach
git checkout main
git merge feature-branch             # Creates merge commit

# Rebase approach
git checkout feature-branch
git rebase main                      # Move commits to tip of main
git checkout main
git merge feature-branch             # Fast-forward merge
```

## Merge Commit Messages

### Default Merge Message
```bash
git merge feature-auth
# Creates: "Merge branch 'feature-auth' into main"
```

### Custom Merge Message
```bash
git merge feature-auth -m "Add user authentication system

- Implement login/logout functionality
- Add password hashing
- Create session management
- Include comprehensive tests"
```

### Edit Merge Message
```bash
git merge feature-auth               # Opens editor for message
```

## Viewing Merge History

### Show Merge Commits
```bash
git log --merges                     # Only merge commits
git log --oneline --graph            # Visual merge history
```

### Show What Was Merged
```bash
git show abc1234                     # Show merge commit details
git log abc1234^1..abc1234^2         # Show commits that were merged
```

### Find Merge that Introduced Commit
```bash
git log --merges --ancestry-path abc1234..main
```

## Best Practices

1. **Keep branches up to date:** Regularly merge main into feature branches
2. **Test before merging:** Ensure all tests pass
3. **Use descriptive merge messages:** Explain what's being integrated
4. **Clean up branches:** Delete merged feature branches
5. **Consider merge strategy:** Choose between merge and rebase based on workflow

### Safe Merge Workflow
```bash
# Update main first
git checkout main
git pull origin main

# Update feature branch
git checkout feature-branch
git merge main                       # Or rebase main

# Merge feature
git checkout main
git merge feature-branch
git push origin main
```

### Code Review Integration
```bash
# Instead of direct merge, use pull requests
git push origin feature-branch
# Create pull request on GitHub/GitLab
# Review and merge through web interface
```

## Troubleshooting Merge Issues

### Merge Conflicts in Binary Files
```bash
git checkout --ours binary-file.jpg  # Keep our version
git checkout --theirs binary-file.jpg # Keep their version
git add binary-file.jpg
```

### Repeated Conflict Resolution
```bash
git config rerere.enabled true       # Remember conflict resolutions
```

### Large Merge Conflicts
```bash
git merge --abort                     # Start over
git rebase main                       # Try rebase instead
# Resolve conflicts in smaller chunks
```

### Performance Issues
```bash
git config merge.tool kdiff3          # Use efficient merge tool
git config core.preloadindex true     # Speed up operations
```

## Related Commands
- `git rebase` - Alternative to merge for linear history
- `git cherry-pick` - Merge single commits
- `git branch` - Manage branches for merging
- `git log` - View merge history
- `git reset` - Undo merges (dangerous)
- `git revert` - Safely undo merges
