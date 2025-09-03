# Git Add Reference Guide

## Overview
`git add` stages changes (files, modifications, deletions) for the next commit. It's the command that tells Git which changes you want to include in your next commit.

## Basic Syntax
```bash
git add <file(s)>
```

## Common Use Cases

### 1. Add Specific File
```bash
git add filename.txt
```
**What it does:** Stages only the specified file for commit.

### 2. Add Multiple Files
```bash
git add file1.txt file2.py file3.js
```
**What it does:** Stages multiple specific files for commit.

### 3. Add All Changes
```bash
git add .
```
**What it does:** Stages all changes in the current directory and subdirectories.

### 4. Add All Changes (Repository-wide)
```bash
git add -A
```
**What it does:** Stages all changes in the entire repository (including deletions).

### 5. Add by File Pattern
```bash
git add *.py          # All Python files
git add src/          # All files in src directory
git add *.txt *.md    # All .txt and .md files
```

## Important Options

| Option | Description |
|--------|-------------|
| `.` | Add all changes in current directory |
| `-A` or `--all` | Add all changes in repository |
| `-u` or `--update` | Add only modified/deleted files (not new files) |
| `-p` or `--patch` | Interactively choose which changes to add |
| `-n` or `--dry-run` | Show what would be added without actually adding |

## Interactive Staging (git add -p)

### Start Interactive Mode
```bash
git add -p
```

### Interactive Options
- `y` - Stage this change
- `n` - Don't stage this change
- `q` - Quit (don't stage remaining changes)
- `a` - Stage this and all remaining changes in file
- `d` - Don't stage this or remaining changes in file
- `s` - Split the current change into smaller pieces
- `e` - Manually edit the change

## Understanding the Staging Area

### Check Status
```bash
git status
```
Shows:
- **Untracked files:** New files Git doesn't know about
- **Changes to be committed:** Staged changes (ready for commit)
- **Changes not staged for commit:** Modified files not yet staged

### See What's Staged
```bash
git diff --staged
```
**What it does:** Shows the changes that are staged for commit.

### See What's Not Staged
```bash
git diff
```
**What it does:** Shows changes in working directory that aren't staged.

## Advanced Examples

### Add Parts of a File
```bash
git add -p filename.txt
```
**What it does:** Lets you choose which parts of the file to stage.

### Add All Except Specific Files
```bash
git add .
git reset filename.txt  # Remove specific file from staging
```

### Add Updated and Deleted Files Only
```bash
git add -u
```
**What it does:** Stages modifications and deletions, but not new files.

### Dry Run (See What Would Be Added)
```bash
git add -n .
```
**What it does:** Shows which files would be added without actually adding them.

## Common Patterns

### Working with New Project
```bash
# Start tracking all files
git add .
git commit -m "Initial commit"
```

### Working on Feature
```bash
# Add specific files as you work
git add src/feature.py
git add tests/test_feature.py
git commit -m "Add new feature"
```

### Selective Staging
```bash
# Stage only production-ready changes
git add -p
# Review each change and decide whether to stage
```

## Best Practices

1. **Stage related changes together:** Group logically related changes in the same commit
2. **Review before staging:** Use `git diff` to review changes before adding
3. **Use interactive mode:** Use `git add -p` for precise control over what gets committed
4. **Stage frequently:** Don't let too many changes accumulate before staging
5. **Avoid `git add .` blindly:** Always check what you're adding with `git status` first

## Common Mistakes to Avoid

### Adding Everything Without Review
```bash
# Dangerous - might add unwanted files
git add .

# Better - review first
git status
git add specific-files
```

### Forgetting to Add New Files
```bash
# This only adds modified files, not new ones
git add -u

# This adds everything including new files
git add -A
```

## Undoing git add

### Remove from Staging Area
```bash
git reset filename.txt      # Remove specific file
git reset                   # Remove all staged changes
```

### Remove New File from Staging
```bash
git rm --cached filename.txt
```

## Related Commands
- `git status` - Check what's staged and unstaged
- `git diff` - See unstaged changes
- `git diff --staged` - See staged changes
- `git commit` - Commit staged changes
- `git reset` - Unstage changes
