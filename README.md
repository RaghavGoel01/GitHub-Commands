# Git Commands Reference Collection

This collection provides comprehensive reference guides for essential Git commands and selected advanced operations.

## Essential Git Commands

### Repository Management
- **[git init](git-init-reference.md)** - Initialize a new Git repository
- **[git clone](git-clone-reference.md)** - Create a local copy of a remote repository

### Basic Workflow Commands
- **[git add](git-add-reference.md)** - Stage changes for commit
- **[git commit](git-commit-reference.md)** - Save staged changes to repository history
- **[git status](git-status-reference.md)** - Show the status of working directory and staging area
- **[git log](git-log-reference.md)** - Display commit history

### Branch Management
- **[git branch](git-branch-reference.md)** - Create, list, and manage branches
- **[git checkout](git-checkout-reference.md)** - Switch branches and restore files

### Remote Operations
- **[git push](git-push-reference.md)** - Upload local changes to remote repository
- **[git pull](git-pull-reference.md)** - Download and merge changes from remote repository
- **[git merge](git-merge-reference.md)** - Combine changes from different branches

## Advanced Commands (Selected)

### Temporary Storage and History Management
- **[git stash](git-stash-reference.md)** - Temporarily save uncommitted changes
- **[git reset](git-reset-reference.md)** - Undo changes and move branch pointers

## Additional References

### Comparison and Analysis
- **[git diff](../git-diff-reference.md)** - Compare changes between commits, branches, and files

## Quick Reference Card

### Daily Workflow
```bash
git status          # Check current state
git add .           # Stage all changes
git commit -m "msg" # Commit with message
git push            # Upload to remote
git pull            # Download from remote
```

### Branch Workflow
```bash
git checkout -b feature-name    # Create and switch to new branch
git add .                       # Stage changes
git commit -m "Implement feature"
git checkout main               # Switch to main
git merge feature-name          # Merge feature
git branch -d feature-name      # Delete merged branch
```

### Emergency Commands
```bash
git stash                       # Save current work
git reset --hard HEAD~1         # Undo last commit (dangerous)
git reflog                      # Find lost commits
git checkout -b backup          # Create backup branch
```

## Usage Tips

1. **Start with basics:** Master `add`, `commit`, `status`, and `log` first
2. **Practice safely:** Use test repositories to learn destructive commands
3. **Read the full guides:** Each reference contains detailed examples and best practices
4. **Use Git help:** Run `git help <command>` for official documentation
5. **Check status frequently:** `git status` is your friend for understanding repository state

## Contributing

These reference guides are designed to be comprehensive yet practical. Each guide includes:
- Overview and basic syntax
- Common use cases with examples
- Important options and flags
- Advanced operations
- Best practices and troubleshooting
- Related commands

For additional Git operations not covered here, refer to the official Git documentation or create additional reference files following the same format.
