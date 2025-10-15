# Git & GitHub

> Version control essentials for developers

[← Back to Roadmap](../learning-roadmap.md)

---

## What is Git?

**Git**: Version control system (tracks code changes)
**GitHub**: Online platform to host Git repositories

---

## Installation

```bash
# Check if installed
git --version

# Install (if needed)
# macOS: brew install git
# Windows: Download from git-scm.com
# Linux: sudo apt-get install git
```

---

## Basic Configuration

```bash
# Set your name and email
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Check configuration
git config --list
```

---

## Essential Commands

### Initialize Repository

```bash
# Create new repository
git init

# Clone existing repository
git clone https://github.com/username/repo.git
```

### Basic Workflow

```bash
# 1. Check status
git status

# 2. Add files to staging
git add filename.js           # Specific file
git add .                     # All files
git add *.js                  # All .js files

# 3. Commit changes
git commit -m "Add login feature"

# 4. Push to GitHub
git push origin main
```

### View Changes

```bash
# See what changed
git diff

# View commit history
git log
git log --oneline
git log --graph --oneline --all
```

---

## Branching

```bash
# Create new branch
git branch feature-name

# Switch to branch
git checkout feature-name

# Create and switch (shortcut)
git checkout -b feature-name

# List all branches
git branch

# Delete branch
git branch -d feature-name
```

### Branch Workflow

```bash
# 1. Create feature branch
git checkout -b add-dark-mode

# 2. Make changes and commit
git add .
git commit -m "Add dark mode toggle"

# 3. Push branch to GitHub
git push origin add-dark-mode

# 4. Create Pull Request on GitHub

# 5. After merge, switch back and delete
git checkout main
git pull origin main
git branch -d add-dark-mode
```

---

## Merging

```bash
# Switch to main branch
git checkout main

# Merge feature branch
git merge feature-name

# If conflicts, resolve them, then:
git add .
git commit -m "Resolve merge conflicts"
```

---

## Undoing Changes

```bash
# Unstage file (keep changes)
git reset filename.js

# Discard changes in file
git checkout -- filename.js

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) - CAREFUL!
git reset --hard HEAD~1

# Revert commit (creates new commit)
git revert commit-hash
```

---

## Working with GitHub

### Push to GitHub

```bash
# First time (create remote)
git remote add origin https://github.com/username/repo.git
git branch -M main
git push -u origin main

# Subsequent pushes
git push
```

### Pull from GitHub

```bash
# Get latest changes
git pull origin main

# Fetch without merging
git fetch origin
```

---

## .gitignore

Create `.gitignore` file to exclude files:

```
# Dependencies
node_modules/

# Environment variables
.env
.env.local

# Build outputs
build/
dist/
.next/

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*
```

---

## Common Workflows

### Daily Workflow

```bash
# Morning: Get latest changes
git pull origin main

# Create feature branch
git checkout -b add-feature

# Work on feature...
# (make changes)

# Stage and commit
git add .
git commit -m "Implement new feature"

# Push to GitHub
git push origin add-feature

# Create Pull Request on GitHub
```

### Fix a Bug

```bash
# Create hotfix branch
git checkout -b fix-bug-123

# Fix the bug
# (make changes)

# Commit
git add .
git commit -m "Fix: Resolve login issue (#123)"

# Push
git push origin fix-bug-123
```

---

## Commit Message Best Practices

### Format

```
<type>: <description>

[optional body]

[optional footer]
```

### Types

```bash
feat: Add new feature
fix: Bug fix
docs: Documentation changes
style: Code formatting
refactor: Code restructuring
test: Adding tests
chore: Maintenance tasks
```

### Examples

```bash
# Good
git commit -m "feat: Add dark mode toggle"
git commit -m "fix: Resolve login redirect issue"
git commit -m "docs: Update README with setup instructions"

# Bad
git commit -m "updated stuff"
git commit -m "fix"
git commit -m "asdfasdf"
```

---

## GitHub Features

### README.md

```markdown
# Project Name

Brief description of your project

## Features

- Feature 1
- Feature 2

## Installation

\`\`\`bash
npm install
npm start
\`\`\`

## Usage

How to use the project

## Technologies

- React
- TypeScript
- Tailwind CSS

## License

MIT
```

### Pull Requests

```
1. Push branch to GitHub
2. Go to repository on GitHub
3. Click "Pull Request"
4. Add description
5. Request review (if team)
6. Merge after approval
```

---

## Collaboration

```bash
# Add collaborators on GitHub
Settings → Collaborators

# Fork a repository
Click "Fork" on GitHub

# Clone your fork
git clone https://github.com/your-username/repo.git

# Add upstream (original repo)
git remote add upstream https://github.com/original-owner/repo.git

# Sync with upstream
git fetch upstream
git merge upstream/main
```

---

## Common Issues

### Merge Conflicts

```bash
# When merge conflicts occur:

# 1. Open conflicted files
# Look for:
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> branch-name

# 2. Choose which changes to keep
# 3. Remove conflict markers
# 4. Stage and commit
git add .
git commit -m "Resolve merge conflicts"
```

### Forgot to Branch

```bash
# If you made changes on main:

# 1. Stash changes
git stash

# 2. Create branch
git checkout -b feature-branch

# 3. Apply stashed changes
git stash pop
```

---

## Interview Questions

**Q: What is Git?**
```
Git is a distributed version control system that tracks
changes in source code during development.
```

**Q: Git vs GitHub?**
```
Git: Version control software (local)
GitHub: Web platform to host Git repositories (remote)

Others: GitLab, Bitbucket
```

**Q: What is a branch?**
```
A parallel version of code. Allows you to work on features
without affecting the main codebase.
```

**Q: What is a merge conflict?**
```
When Git can't automatically resolve differences between
two commits. Happens when same lines changed differently.
```

**Q: git pull vs git fetch?**
```
git fetch: Downloads changes but doesn't merge
git pull: Downloads and merges (fetch + merge)
```

---

## Quick Reference

```bash
# Setup
git init
git clone <url>

# Status
git status
git log

# Changes
git add <file>
git add .
git commit -m "message"

# Branching
git branch <name>
git checkout <name>
git checkout -b <name>

# Sync
git pull
git push

# Undo
git reset <file>
git reset --hard HEAD~1

# Remote
git remote add origin <url>
git remote -v
```

---

## Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Learn Git Branching](https://learngitbranching.js.org/) (Interactive)
- [Oh My Git!](https://ohmygit.org/) (Game)

---

**Next**: [NPM & Package Management](./npm.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

