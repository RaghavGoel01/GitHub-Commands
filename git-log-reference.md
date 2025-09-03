# Git Log Reference Guide

## Overview
`git log` displays the commit history for the repository, showing commits in reverse chronological order (newest first).

## Basic Syntax
```bash
git log [options] [revision range] [path]
```

## Common Use Cases

### 1. Basic Log
```bash
git log
```
**What it does:** Shows detailed commit history with full commit messages.

### 2. One-Line Log
```bash
git log --oneline
```
**What it does:** Shows condensed commit history, one commit per line.

### 3. Graphical Log
```bash
git log --graph --oneline --all
```
**What it does:** Shows branch structure and merge history visually.

### 4. Limited Number of Commits
```bash
git log -5                    # Last 5 commits
git log --oneline -10         # Last 10 commits, one line each
```

## Essential Options

| Option | Description |
|--------|-------------|
| `--oneline` | Compact format, one line per commit |
| `--graph` | Show branch and merge history visually |
| `--all` | Show all branches |
| `-n <number>` | Limit number of commits shown |
| `--since="date"` | Show commits since date |
| `--until="date"` | Show commits until date |
| `--author="name"` | Show commits by specific author |

## Formatting Options

### Pretty Formatting
```bash
git log --pretty=format:"%h %an %ar %s"
```
**Output:** `abc1234 John Doe 2 hours ago Add user authentication`

### Common Format Placeholders
| Placeholder | Description |
|------------|-------------|
| `%H` | Full commit hash |
| `%h` | Short commit hash |
| `%an` | Author name |
| `%ae` | Author email |
| `%ar` | Author date (relative) |
| `%ad` | Author date (absolute) |
| `%s` | Subject (first line of commit message) |
| `%b` | Body (rest of commit message) |

### Preset Pretty Formats
```bash
git log --pretty=oneline      # Hash and subject
git log --pretty=short        # Hash, author, subject
git log --pretty=full         # Hash, author, committer, subject
git log --pretty=fuller       # More detailed information
```

## Filtering Commits

### By Date
```bash
git log --since="2023-01-01"
git log --until="2023-12-31"
git log --since="1 week ago"
git log --since="2 days ago"
git log --after="2023-06-01" --before="2023-06-30"
```

### By Author
```bash
git log --author="John Doe"
git log --author="john@email.com"
git log --committer="Jane Smith"
```

### By Commit Message
```bash
git log --grep="bug fix"
git log --grep="feature" --grep="add" --all-match
```

### By File Changes
```bash
git log -- filename.txt              # Commits affecting specific file
git log --follow -- filename.txt     # Follow file renames
git log src/                          # Commits affecting directory
```

## Advanced Log Views

### Graph View with Details
```bash
git log --graph --pretty=format:"%h %an %ar %s" --all
```

### Show File Changes
```bash
git log --stat                       # Show files changed in each commit
git log --name-only                  # Show only file names
git log --name-status                # Show file names and change type
```

### Show Actual Changes
```bash
git log -p                           # Show full diff for each commit
git log -p -2                        # Show diff for last 2 commits
git log -p -- filename.txt          # Show diff for specific file
```

## Viewing Specific Commits

### Show Specific Commit
```bash
git show abc1234                     # Show specific commit
git show HEAD                        # Show latest commit
git show HEAD~1                      # Show previous commit
```

### Compare Commits
```bash
git log HEAD~5..HEAD                 # Last 5 commits
git log main..feature-branch         # Commits in feature-branch not in main
git log --left-right main...feature  # Show which side each commit came from
```

## Useful Log Combinations

### Developer's Daily View
```bash
git log --oneline --graph --decorate --all -10
```

### Recent Activity
```bash
git log --since="1 week ago" --author="$(git config user.name)" --oneline
```

### File History
```bash
git log --follow --patch -- filename.txt
```

### Branch Comparison
```bash
git log --oneline --graph main..feature-branch
```

## Searching Through History

### Search in Commit Messages
```bash
git log --grep="bug" --oneline
git log --grep="fix" --grep="error" --all-match
```

### Search in Code Changes
```bash
git log -S "function_name"           # When function_name was added/removed
git log -G "regex_pattern"           # When regex pattern changed
```

### Search by Author and Message
```bash
git log --author="John" --grep="feature" --all-match
```

## Visual Log Formats

### Compact Branch View
```bash
git log --graph --pretty=format:"%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset" --abbrev-commit --all
```

### Simplified Branch Tree
```bash
git log --graph --oneline --decorate --all
```

### Last 20 with Stats
```bash
git log --oneline --stat -20
```

## Date and Time Formats

### Relative Dates
```bash
git log --since="2 weeks ago"
git log --since="3 days ago"
git log --until="1 hour ago"
```

### Absolute Dates
```bash
git log --since="2023-01-01"
git log --since="Jan 1 2023"
git log --after="2023-06-01 14:30"
```

### Format Date Output
```bash
git log --date=short                 # YYYY-MM-DD
git log --date=relative              # 2 weeks ago
git log --date=local                 # Local timezone
git log --date=iso                   # ISO 8601 format
```

## Performance and Large Repositories

### Limit Output for Performance
```bash
git log --oneline -100               # Only last 100 commits
git log --since="1 month ago"        # Only recent commits
```

### Skip Merge Commits
```bash
git log --no-merges                  # Skip merge commits
git log --merges                     # Show only merge commits
```

## Common Workflows

### Daily Standup Review
```bash
git log --since="yesterday" --author="$(git config user.name)" --oneline
```

### Release Notes Preparation
```bash
git log --since="v1.0" --pretty=format:"- %s (%h)" --no-merges
```

### Code Review Preparation
```bash
git log main..feature-branch --oneline
```

### Finding When Bug Was Introduced
```bash
git log --grep="bug" --since="1 month ago" -p
```

## Troubleshooting Log Issues

### Too Much Output
```bash
git log --oneline -20                # Limit to 20 commits
git log | head -50                   # Use head to limit output
```

### Missing Commits
```bash
git log --all                        # Include all branches
git reflog                           # Show all ref changes
```

### Slow Log Performance
```bash
git log --oneline                    # Use simpler format
git log --since="1 week ago"         # Limit time range
```

## Best Practices

1. **Use appropriate detail level:** Choose between `--oneline`, `--stat`, or `-p` based on needs
2. **Limit scope:** Use date ranges or commit limits for large repositories
3. **Visual representation:** Use `--graph` to understand branch structure
4. **Search efficiently:** Use `--grep`, `--author`, or file paths to find specific commits
5. **Combine options:** Mix formatting and filtering options for precise results

## Related Commands
- `git show` - Show specific commit details
- `git diff` - Compare changes between commits
- `git blame` - Show who changed each line
- `git reflog` - Show reference log
- `gitk` - Graphical history viewer
