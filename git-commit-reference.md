# Git Commit Reference Guide

## Overview
`git commit` creates a snapshot of the staged changes and saves it to the repository history with a descriptive message.

## Basic Syntax
```bash
git commit -m "commit message"
```

## Common Use Cases

### 1. Basic Commit
```bash
git commit -m "Add user authentication feature"
```
**What it does:** Commits all staged changes with the specified message.

### 2. Commit with Detailed Message
```bash
git commit -m "Add user authentication" -m "- Implement login/logout functionality
- Add password hashing
- Create user session management"
```
**What it does:** Creates a commit with both a title and detailed description.

### 3. Commit All Modified Files
```bash
git commit -am "Fix styling issues"
```
**What it does:** Automatically stages all modified files and commits them (doesn't include new files).

### 4. Open Editor for Commit Message
```bash
git commit
```
**What it does:** Opens your default text editor to write a detailed commit message.

## Important Options

| Option | Description |
|--------|-------------|
| `-m <message>` | Specify commit message inline |
| `-a` | Automatically stage modified files |
| `--amend` | Modify the last commit |
| `--no-edit` | Use previous commit message (with --amend) |
| `-v` | Show diff in commit message editor |
| `--dry-run` | Show what would be committed |

## Writing Good Commit Messages

### Basic Format
```
Short (50 chars or less) summary

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. The blank line separating the summary from the body
is critical; tools like rebase can get confused if you run the two
together.

Further paragraphs come after blank lines.

- Bullet points are okay, too
- Use a hyphen or asterisk for the bullet
```

### Good Commit Message Examples
```bash
git commit -m "Fix null pointer exception in user service"

git commit -m "Add password reset functionality" -m "
- Create password reset endpoint
- Add email notification service
- Update user model with reset tokens
- Add frontend reset form component"

git commit -m "docs: Update API documentation for v2.0"

git commit -m "refactor: Extract common validation logic"
```

### Conventional Commit Format
```bash
git commit -m "feat: add shopping cart functionality"
git commit -m "fix: resolve memory leak in image processor"
git commit -m "docs: update installation instructions"
git commit -m "style: fix code formatting issues"
git commit -m "refactor: simplify authentication logic"
git commit -m "test: add unit tests for user service"
```

## Advanced Commit Operations

### Amend Last Commit
```bash
# Add more changes to last commit
git add forgotten-file.txt
git commit --amend --no-edit

# Change last commit message
git commit --amend -m "New commit message"
```

### Commit with Specific Author
```bash
git commit -m "Fix bug" --author="John Doe <john@example.com>"
```

### Commit with Specific Date
```bash
git commit -m "Fix bug" --date="2023-01-15 10:30:00"
```

### Sign Commits (GPG)
```bash
git commit -S -m "Signed commit"
```

## Viewing Commit Information

### Show Last Commit
```bash
git show
```

### Show Commit History
```bash
git log
git log --oneline
git log --graph --oneline --all
```

### Show What Would Be Committed
```bash
git diff --staged
```

## Working with Staged Changes

### Check What's Staged
```bash
git status
```

### Unstage Changes Before Commit
```bash
git reset filename.txt    # Unstage specific file
git reset                # Unstage all changes
```

## Common Workflows

### Feature Development
```bash
# Work on feature
git add src/new-feature.py
git add tests/test-new-feature.py
git commit -m "feat: implement user profile management

- Add user profile model
- Create profile update endpoints
- Add profile picture upload
- Include comprehensive tests"
```

### Bug Fix
```bash
# Fix bug
git add src/buggy-file.py
git commit -m "fix: resolve null pointer in payment processing

The payment processor was not properly handling null customer
objects when processing refunds. Added null checks and appropriate
error handling.

Fixes #123"
```

### Quick Fix
```bash
# Quick fix for typo
git add README.md
git commit -m "docs: fix typo in installation instructions"
```

## Best Practices

1. **Commit frequently:** Make small, logical commits rather than large ones
2. **Write clear messages:** Describe what and why, not just what
3. **Use present tense:** "Add feature" not "Added feature"
4. **Keep first line short:** 50 characters or less for the summary
5. **Reference issues:** Include issue numbers when relevant
6. **Group related changes:** Each commit should represent one logical change

### Good vs Bad Commit Messages

**Good:**
```bash
git commit -m "Add input validation for email addresses"
git commit -m "Refactor database connection pooling"
git commit -m "Fix memory leak in image processing pipeline"
```

**Bad:**
```bash
git commit -m "stuff"
git commit -m "fixed things"
git commit -m "WIP"
git commit -m "asdfasdf"
```

## Undoing Commits

### Undo Last Commit (Keep Changes)
```bash
git reset --soft HEAD~1
```

### Undo Last Commit (Discard Changes)
```bash
git reset --hard HEAD~1
```

### Create Reverse Commit
```bash
git revert HEAD
```

## Common Issues

### Nothing to Commit
```bash
# Make sure you've staged changes
git status
git add .
git commit -m "Your message"
```

### Empty Commit Message
```bash
# Git will reject empty messages
git commit -m "Add meaningful message here"
```

### Large Commit
If your commit is too large, consider splitting it:
```bash
# Reset and stage changes incrementally
git reset
git add file1.py
git commit -m "Part 1: Add core functionality"
git add file2.py
git commit -m "Part 2: Add helper functions"
```

## Related Commands
- `git add` - Stage changes for commit
- `git status` - Check what's ready to commit
- `git log` - View commit history
- `git show` - Show commit details
- `git reset` - Undo commits or unstage changes
- `git revert` - Create reverse commits
