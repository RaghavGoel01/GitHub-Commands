# Git Clone Reference Guide

## Overview
`git clone` creates a local copy of a remote Git repository, including all files, branches, and commit history.

## Basic Syntax
```bash
git clone <repository_url> [directory]
```

## Common Use Cases

### 1. Clone from GitHub/GitLab
```bash
git clone https://github.com/username/repository.git
```
**What it does:** Downloads the entire repository to a new folder with the repository name.

### 2. Clone to Specific Directory
```bash
git clone https://github.com/username/repository.git my-local-folder
```
**What it does:** Clones the repository into a directory named `my-local-folder`.

### 3. Clone Specific Branch
```bash
git clone -b branch-name https://github.com/username/repository.git
```
**What it does:** Clones only the specified branch instead of the default branch.

### 4. Shallow Clone (Recent Commits Only)
```bash
git clone --depth 1 https://github.com/username/repository.git
```
**What it does:** Clones only the most recent commit, making the download faster and smaller.

## Important Options

| Option | Description |
|--------|-------------|
| `-b <branch>` | Clone specific branch |
| `--depth <depth>` | Create shallow clone with limited history |
| `--single-branch` | Clone only one branch |
| `--bare` | Clone as bare repository |
| `--mirror` | Clone as mirror (includes all refs) |
| `--recursive` | Clone with submodules |

## SSH vs HTTPS Cloning

### HTTPS (easier setup)
```bash
git clone https://github.com/username/repository.git
```
- No SSH key setup required
- May require username/password for private repos
- Works through firewalls

### SSH (more secure)
```bash
git clone git@github.com:username/repository.git
```
- Requires SSH key setup
- No password prompts once configured
- More secure for frequent use

## Advanced Examples

### Clone with Submodules
```bash
git clone --recursive https://github.com/username/repository.git
```

### Clone Specific Commit Depth
```bash
git clone --depth 5 https://github.com/username/repository.git
```

### Clone and Rename Origin
```bash
git clone -o upstream https://github.com/username/repository.git
```

## What Happens During Clone

1. Creates new directory (or uses specified name)
2. Downloads all repository data
3. Sets up remote tracking (usually called 'origin')
4. Checks out default branch
5. Sets up local branch to track remote branch

## Working with Cloned Repository

### Check Remote Information
```bash
git remote -v
```

### See All Branches (including remote)
```bash
git branch -a
```

### Switch to Different Branch
```bash
git checkout branch-name
```

## Common Issues and Solutions

### Large Repository Download
```bash
# Use shallow clone for faster download
git clone --depth 1 <url>

# Convert to full repository later if needed
git fetch --unshallow
```

### Permission Denied (SSH)
```bash
# Check SSH key setup
ssh -T git@github.com

# Use HTTPS instead
git clone https://github.com/username/repository.git
```

### Clone Specific Folder Only
Git doesn't support partial clones of directories, but you can:
```bash
# Use sparse-checkout after cloning
git clone <url>
cd repository
git config core.sparseCheckout true
echo "path/to/folder/*" > .git/info/sparse-checkout
git read-tree -m -u HEAD
```

## Best Practices

1. **Choose appropriate protocol:** Use SSH for frequent access, HTTPS for occasional use
2. **Use shallow clones:** For CI/CD or when you don't need full history
3. **Check repository size:** Large repos may need special handling
4. **Verify source:** Only clone from trusted sources

## Related Commands
- `git fetch` - Download changes from remote
- `git pull` - Fetch and merge changes
- `git remote` - Manage remote repositories
- `git branch` - List and manage branches
