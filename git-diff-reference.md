# Git Diff - Complete Reference Guide

## What `git diff` Does

`git diff` shows the **differences between various states** of your Git repository. It compares content and shows you exactly what has changed - which lines were added, removed, or modified.

## Basic Syntax and Usage

### 1. `git diff` (no arguments)
Shows unstaged changes in your working directory compared to the staging area (index).

**Example:**
```bash
git diff
```

**Output might look like:**
```diff
diff --git a/file.txt b/file.txt
index 1234567..abcdefg 100644
--- a/file.txt
+++ b/file.txt
@@ -1,3 +1,4 @@
 Hello World
-Old line to be removed
+New line that was added
+Another new line
 Existing line
```

**Reading the output:**
- `---` refers to the old version
- `+++` refers to the new version
- `-` means line was removed (red in terminal)
- `+` means line was added (green in terminal)
- Lines without +/- are context (unchanged)

### 2. `git diff --staged` (or `git diff --cached`)
Shows staged changes (what you've added with `git add`) compared to the last commit.

```bash
git add file.txt
git diff --staged
```

### 3. `git diff HEAD`
Shows all changes (both staged and unstaged) compared to the last commit.

## Comparing Different Commits/Branches

### 4. `git diff commit1 commit2`
Compare two specific commits:
```bash
git diff abc1234 def5678
git diff HEAD~1 HEAD        # Compare previous commit to current
git diff HEAD~2..HEAD       # Same as above, alternative syntax
```

### 5. `git diff branch1 branch2`
Compare two branches:
```bash
git diff main feature-branch
git diff origin/main main    # Compare local main to remote main
```

## Useful Options and Flags

### 6. `git diff --name-only`
Shows only the names of changed files:
```bash
git diff --name-only
```
**Output:**
```
src/app.js
README.md
package.json
```

### 7. `git diff --name-status`
Shows files with their change status:
```bash
git diff --name-status origin/main
```
**Output:**
```
M    src/app.js          # Modified
A    src/new-file.js     # Added
D    old-file.js         # Deleted
R100 old-name.js new-name.js  # Renamed (100% similarity)
```

**Status codes:**
- **A** = Added
- **M** = Modified  
- **D** = Deleted
- **R** = Renamed
- **C** = Copied
- **T** = Type changed
- **U** = Unmerged

### 8. `git diff --stat`
Shows a summary with statistics:
```bash
git diff --stat
```
**Output:**
```
src/app.js     | 15 +++++++++------
README.md      |  3 +++
package.json   |  1 +
3 files changed, 13 insertions(+), 6 deletions(-)
```

### 9. `git diff --diff-filter=STATUS`
Filter by change type:
```bash
git diff --name-status --diff-filter=A    # Only added files
git diff --name-status --diff-filter=M    # Only modified files
git diff --name-status --diff-filter=D    # Only deleted files
git diff --name-status --diff-filter=AM   # Added OR modified files
```

## Specific File/Directory Comparisons

### 10. `git diff [commit] -- [file]`
Compare specific files:
```bash
git diff HEAD~1 -- src/app.js              # Compare file to previous commit
git diff main feature-branch -- README.md  # Compare file between branches
git diff -- src/                           # Compare only src/ directory
```

## Real-World Examples

### Example 1: Before Committing
```bash
# See what you're about to commit
git add .
git diff --staged

# See all changes since last commit
git diff HEAD
```

### Example 2: Comparing Branches
```bash
# What's different between my branch and main?
git diff main..my-feature-branch

# What files changed?
git diff --name-only main..my-feature-branch

# Just see the summary
git diff --stat main..my-feature-branch
```

### Example 3: Investigating History
```bash
# What changed in the last commit?
git diff HEAD~1 HEAD

# What changed between two specific commits?
git diff abc1234..def5678

# What files were modified in last 3 commits?
git diff --name-status HEAD~3..HEAD
```

## Advanced Options

### 11. `git diff --word-diff`
Shows differences at word level instead of line level:
```bash
git diff --word-diff
```
**Output:** `Hello [-old-]{+new+} world`

### 12. `git diff --no-index`
Compare files outside of Git:
```bash
git diff --no-index file1.txt file2.txt
```

### 13. `git diff --ignore-whitespace`
Ignore whitespace changes:
```bash
git diff -w              # Short form
git diff --ignore-whitespace
```

## Common Use Cases

### Pre-commit Review
```bash
# Review all changes before committing
git diff HEAD

# Review only staged changes
git diff --cached

# Get a summary of what will be committed
git diff --stat --cached
```

### Branch Comparison
```bash
# See what's new in feature branch
git diff main..feature-branch

# See what files changed between branches
git diff --name-only main..feature-branch

# See summary statistics
git diff --stat main..feature-branch
```

### Debugging and Investigation
```bash
# What changed in the last commit?
git diff HEAD~1

# Compare two specific versions
git diff v1.0..v2.0

# See changes in specific directory
git diff HEAD~1 -- src/
```

### Working with Remote Branches
```bash
# Compare local branch to remote
git diff origin/main

# See what you'll push
git diff origin/main..HEAD

# See what's in remote that you don't have
git diff HEAD..origin/main
```

## Quick Reference Cheat Sheet

| Command | Purpose |
|---------|---------|
| `git diff` | Working directory vs staging area |
| `git diff --staged` | Staging area vs last commit |
| `git diff HEAD` | Working directory vs last commit |
| `git diff branch1 branch2` | Compare two branches |
| `git diff --name-only` | Show only filenames |
| `git diff --name-status` | Show filenames with status |
| `git diff --stat` | Show summary statistics |
| `git diff --diff-filter=A` | Show only added files |
| `git diff HEAD~1 HEAD` | Compare last two commits |
| `git diff -- file.txt` | Compare specific file |

## Tips and Best Practices

1. **Always review before committing**: Use `git diff --cached` to see what you're about to commit
2. **Use --name-only for overview**: When you just want to see which files changed
3. **Filter by status**: Use `--diff-filter` to focus on specific types of changes
4. **Compare branches before merging**: Use `git diff main..feature-branch` to see what you're merging
5. **Use -- for file paths**: Helps Git distinguish between branches and file paths
6. **Combine with other tools**: Pipe output to `less`, `grep`, or other tools for better analysis

## Example from Our Flamegraph Problem

In our recent flamegraph analysis problem, we used:

```bash
# 1. See what's different between branches
git diff --name-status origin/flamegraph-analysis

# 2. Filter to see only new files  
git diff --name-status --diff-filter=A origin/flamegraph-analysis

# 3. See full diff for understanding the scope
git diff origin/flamegraph-analysis
```

This helped identify that most files were "renamed" (moved from subdirectory to root) and helped us extract only the truly NEW flamegraph functionality.

## Summary

`git diff` is essential for:
- **Reviewing changes** before committing
- **Comparing branches** before merging  
- **Understanding what changed** between commits
- **Debugging** when things break
- **Code reviews** and collaboration

The key is understanding what you're comparing: working directory vs staging area vs commits vs branches!

---

*Created: September 3, 2025*  
*Reference for Git diff commands and usage patterns*
