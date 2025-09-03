# Git Push Reference Guide

## Overview
`git push` uploads local repository content to a remote repository, sharing your commits with others.

## Basic Syntax
```bash
git push [remote] [branch]
```

## Common Use Cases

### 1. Push to Default Remote (Origin)
```bash
git push                             # Push current branch to its upstream
git push origin                      # Push current branch to origin
git push origin main                 # Push main branch to origin
```

### 2. Push New Branch
```bash
git push -u origin feature-login     # Push and set upstream tracking
git push --set-upstream origin new-branch  # Alternative syntax
```

### 3. Push All Branches
```bash
git push origin --all                # Push all local branches
git push --all                       # Push all branches to default remote
```

### 4. Push Tags
```bash
git push origin v1.0                 # Push specific tag
git push origin --tags               # Push all tags
git push --tags                      # Push all tags to default remote
```

## Important Options

| Option | Description |
|--------|-------------|
| `-u` or `--set-upstream` | Set upstream tracking for branch |
| `--all` | Push all branches |
| `--tags` | Push all tags |
| `-f` or `--force` | Force push (dangerous) |
| `--force-with-lease` | Safer force push |
| `-n` or `--dry-run` | Show what would be pushed |
| `--delete` | Delete remote branch or tag |

## Setting Up Upstream Tracking

### First Push of New Branch
```bash
git checkout -b feature-auth
git add .
git commit -m "Add authentication"
git push -u origin feature-auth      # Sets up tracking
```

### Subsequent Pushes
```bash
git push                             # No need to specify remote/branch
```

### Check Tracking Status
```bash
git branch -vv                       # Show tracking information
```

## Working with Remote Branches

### Push to Different Remote
```bash
git remote add upstream https://github.com/original/repo.git
git push upstream main               # Push to upstream remote
```

### Push to Different Branch Name
```bash
git push origin local-branch:remote-branch    # Push local branch to different remote name
git push origin main:production               # Push main to production branch
```

### Create Remote Branch
```bash
git push origin HEAD                 # Push current branch with same name
git push origin HEAD:new-remote-branch       # Push to new remote branch
```

## Force Pushing (Use with Caution)

### When Force Push is Needed
- After rebase or amend on pushed commits
- When you need to overwrite remote history

### Safe Force Push
```bash
git push --force-with-lease origin main      # Safer than --force
```

### Dangerous Force Push
```bash
git push --force origin main         # Can overwrite others' work
git push -f origin main              # Short form (equally dangerous)
```

### Why --force-with-lease is Better
```bash
# Checks if remote has changes you don't have locally
git push --force-with-lease origin main

# If someone else pushed, it will fail safely
# If no one else pushed, it will succeed
```

## Deleting Remote Content

### Delete Remote Branch
```bash
git push origin --delete feature-old        # Delete remote branch
git push origin :feature-old                # Alternative syntax
```

### Delete Remote Tag
```bash
git push origin --delete v1.0               # Delete remote tag
git push origin :refs/tags/v1.0             # Alternative syntax
```

### Delete Multiple Branches
```bash
git push origin --delete branch1 branch2    # Delete multiple branches
```

## Push with Tags

### Push Commits and Tags Together
```bash
git push origin main --tags                 # Push branch and all tags
```

### Push Specific Tag
```bash
git tag v1.0
git push origin v1.0                        # Push specific tag
```

### Push Annotated vs Lightweight Tags
```bash
git tag v1.0                                # Lightweight tag
git tag -a v1.0 -m "Version 1.0"           # Annotated tag
git push origin v1.0                        # Push either type
```

## Advanced Push Operations

### Push to Multiple Remotes
```bash
git remote set-url --add --push origin https://github.com/user/repo1.git
git remote set-url --add --push origin https://github.com/user/repo2.git
git push origin main                         # Pushes to both remotes
```

### Push with Refspec
```bash
git push origin HEAD:refs/heads/main         # Full refspec syntax
git push origin +main:main                   # Force push with refspec
```

### Push Empty Commit
```bash
git commit --allow-empty -m "Trigger CI"
git push origin main                         # Push empty commit
```

## Checking Before Push

### Dry Run
```bash
git push --dry-run origin main              # See what would be pushed
```

### See What Will Be Pushed
```bash
git log origin/main..main --oneline         # Commits to be pushed
git diff origin/main..main                  # Changes to be pushed
```

### Check Remote Status
```bash
git remote show origin                      # Show remote information
git ls-remote origin                        # List remote references
```

## Common Push Workflows

### Feature Development
```bash
# Create and push feature branch
git checkout -b feature-payment
git add .
git commit -m "Implement payment processing"
git push -u origin feature-payment

# Continue development
git add .
git commit -m "Add payment validation"
git push                                    # Automatic upstream
```

### Hotfix Workflow
```bash
# Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix-security
git add .
git commit -m "Fix security vulnerability"
git push -u origin hotfix-security

# After review, merge and push
git checkout main
git merge hotfix-security
git push origin main
git push origin --delete hotfix-security   # Clean up remote branch
```

### Release Workflow
```bash
# Tag and push release
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin main
git push origin v1.0.0                     # Push tag separately
```

## Handling Push Errors

### Rejected Push (Non-Fast-Forward)
```bash
# Error: Updates were rejected because the tip of your current branch is behind
git pull origin main                        # Get remote changes first
git push origin main                        # Then push

# Alternative: rebase instead of merge
git fetch origin
git rebase origin/main
git push origin main
```

### Permission Denied
```bash
# Check SSH key or credentials
ssh -T git@github.com                       # Test SSH connection

# Or use HTTPS with token
git remote set-url origin https://token@github.com/user/repo.git
```

### Large File Issues
```bash
# If push is rejected due to large files
git filter-branch --tree-filter 'rm -f large-file.zip' HEAD
git push --force-with-lease origin main
```

## Push Hooks and CI/CD

### Pre-Push Hook
```bash
# Create .git/hooks/pre-push script
#!/bin/sh
echo "Running tests before push..."
npm test || exit 1                          # Exit if tests fail
```

### Push to Trigger CI
```bash
git push origin main                        # Triggers CI pipeline
git push origin --tags                      # May trigger release pipeline
```

### Skip CI (if supported)
```bash
git commit -m "Update docs [skip ci]"
git push origin main                        # Many CI systems skip on [skip ci]
```

## Best Practices

1. **Pull before push:** Always get latest changes first
2. **Use --force-with-lease:** Safer than --force
3. **Push small, frequent commits:** Easier to review and revert
4. **Set up tracking:** Use `-u` for new branches
5. **Test before push:** Run tests locally first

### Safe Push Workflow
```bash
git status                                  # Check current state
git pull origin main                        # Get latest changes
# Resolve conflicts if any
git push origin main                        # Safe to push
```

### Branch Protection
```bash
# On GitHub/GitLab, set up branch protection rules:
# - Require pull request reviews
# - Require status checks
# - Restrict who can push to main
```

## Troubleshooting Push Issues

### Push Takes Too Long
```bash
git config http.postBuffer 524288000       # Increase buffer for large pushes
git push --progress origin main            # Show progress
```

### Authentication Issues
```bash
# Update credentials
git config --global credential.helper store
git push origin main                        # Will prompt for credentials

# Or use SSH keys
ssh-keygen -t ed25519 -C "your_email@example.com"
# Add public key to GitHub/GitLab
```

### Network Issues
```bash
git config --global http.lowSpeedLimit 1000
git config --global http.lowSpeedTime 300  # Timeout settings
```

## Related Commands
- `git pull` - Fetch and merge from remote
- `git fetch` - Download from remote without merging
- `git remote` - Manage remote repositories
- `git branch` - Manage branches
- `git tag` - Create and manage tags
