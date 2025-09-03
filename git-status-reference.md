# Git Status Reference Guide

## Overview
`git status` shows the current state of your working directory and staging area. It displays which files are modified, staged, untracked, or deleted.

## Basic Syntax
```bash
git status [options]
```

## Understanding Git Status Output

### Sample Output Breakdown
```bash
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   src/app.py
        new file:   src/config.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md
        deleted:    old-file.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        temp.log
        .DS_Store
```

## Status Sections Explained

### 1. Branch Information
```bash
On branch main
Your branch is up to date with 'origin/main'.
```
- Shows current branch name
- Shows relationship to remote branch

### 2. Changes to be Committed (Staged)
```bash
Changes to be committed:
        modified:   src/app.py
        new file:   src/config.py
```
- Files ready to be included in next commit
- Green color in terminal

### 3. Changes Not Staged for Commit
```bash
Changes not staged for commit:
        modified:   README.md
        deleted:    old-file.txt
```
- Modified files that haven't been staged
- Red color in terminal

### 4. Untracked Files
```bash
Untracked files:
        temp.log
        .DS_Store
```
- New files Git doesn't know about
- Red color in terminal

## Common Status Options

| Option | Description |
|--------|-------------|
| `-s` or `--short` | Show short format status |
| `-b` or `--branch` | Show branch information |
| `--porcelain` | Machine-readable output |
| `--ignored` | Show ignored files too |
| `-u` or `--untracked-files` | Control untracked files display |

## Short Status Format

### Basic Short Status
```bash
git status -s
```

### Short Status Symbols
```bash
 M README.md          # Modified, not staged
M  src/app.py         # Modified, staged
A  src/config.py      # Added (new file staged)
D  old-file.txt       # Deleted, staged
?? temp.log           # Untracked file
!! .DS_Store          # Ignored file (with --ignored)
```

### Two-Column Format
- **Left column:** Staging area status
- **Right column:** Working directory status

```bash
MM file.txt           # Modified in both staging and working directory
AM file.txt           # Added to staging, modified in working directory
```

## Interpreting Branch Status

### Up to Date
```bash
Your branch is up to date with 'origin/main'.
```

### Ahead of Remote
```bash
Your branch is ahead of 'origin/main' by 2 commits.
```

### Behind Remote
```bash
Your branch is behind 'origin/main' by 1 commit.
```

### Diverged
```bash
Your branch and 'origin/main' have diverged,
and have 2 and 1 different commits each, respectively.
```

## Common Scenarios and Actions

### Clean Working Directory
```bash
On branch main
nothing to commit, working tree clean
```
**Action:** All changes are committed, nothing to do.

### New Files to Track
```bash
Untracked files:
        new-feature.py
```
**Action:** 
```bash
git add new-feature.py
```

### Modified Files to Stage
```bash
Changes not staged for commit:
        modified:   existing-file.py
```
**Action:**
```bash
git add existing-file.py
```

### Ready to Commit
```bash
Changes to be committed:
        modified:   file1.py
        new file:   file2.py
```
**Action:**
```bash
git commit -m "Your commit message"
```

## Working with Status Output

### Check Before Adding
```bash
git status                  # See what's changed
git add specific-file.py    # Add specific files
git status                  # Verify what's staged
```

### Check Before Committing
```bash
git status                  # See what's staged
git diff --staged          # Review staged changes
git commit -m "Message"    # Commit when ready
```

### Check After Operations
```bash
git pull                   # Pull changes
git status                 # Check for conflicts
git add .                  # Resolve if needed
git commit -m "Merge"      # Commit merge
```

## Advanced Status Usage

### Show Ignored Files
```bash
git status --ignored
```

### Porcelain Format (for Scripts)
```bash
git status --porcelain
```
**Output:**
```
 M README.md
M  src/app.py
A  src/config.py
?? temp.log
```

### Control Untracked Files Display
```bash
git status -u no           # Don't show untracked files
git status -u normal       # Show untracked files and directories
git status -u all          # Show individual files in untracked directories
```

## Combining with Other Commands

### Status with Branch Info
```bash
git status -b
```

### Compact Status Check
```bash
git status -s -b
```

### Check Status and Differences
```bash
git status
git diff                   # See unstaged changes
git diff --staged         # See staged changes
```

## Best Practices

1. **Check frequently:** Run `git status` often to understand your repository state
2. **Before committing:** Always check status to see what will be committed
3. **After operations:** Check status after pull, merge, or rebase operations
4. **Use short format:** Use `-s` for quick status checks
5. **Clean workspace:** Regularly commit or stash changes to keep status clean

## Common Workflows

### Daily Development Check
```bash
git status                 # See current state
git add .                  # Stage changes
git status                 # Confirm what's staged
git commit -m "Message"    # Commit changes
git status                 # Verify clean state
```

### Before Switching Branches
```bash
git status                 # Check for uncommitted changes
git add .                  # Stage everything
git commit -m "WIP"        # Commit or...
git stash                  # ...stash changes
git checkout other-branch  # Switch branches
```

### After Pulling Changes
```bash
git pull origin main       # Pull latest changes
git status                 # Check for merge conflicts
# Resolve conflicts if any
git add .                  # Stage resolved conflicts
git commit -m "Merge"      # Commit merge
```

## Troubleshooting Status Issues

### Files Showing as Modified When Unchanged
```bash
# Check line ending issues
git config core.autocrlf true   # Windows
git config core.autocrlf input  # Mac/Linux

# Check file permissions
git config core.filemode false  # Ignore permission changes
```

### Status Takes Long Time
```bash
# Check for large untracked directories
git status -u no

# Add patterns to .gitignore
echo "large-directory/" >> .gitignore
echo "*.log" >> .gitignore
```

## Related Commands
- `git diff` - See specific changes
- `git add` - Stage changes
- `git commit` - Commit staged changes
- `git log` - View commit history
- `git branch` - Check branch information
