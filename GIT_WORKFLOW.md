# Git Workflow Guide for CodeSnip HW7

This guide explains the git branching, committing, and merging strategy for the CodeSnip project following the CS1060 HW7 requirements.

## Core Principles

1. **Main branch**: Always deployable, passes all tests
2. **Feature branches**: One per Linear ticket
3. **Frequent commits**: With clear messages including ticket ID
4. **Rebase before merge**: Keep history clean
5. **One commit per feature**: Final state after squash/reorder

## Branch Naming Convention

```
feature/codesnip-X-short-description
bugfix/codesnip-X-short-description
hotfix/critical-issue-name
```

### Examples
```
feature/codesnip-4-snippet-api
feature/codesnip-6-syntax-highlighting
bugfix/codesnip-4-auth-timeout
```

## Typical Workflow for One Component

### 1. Start New Feature

```bash
# Update main with latest changes
git checkout main
git pull --rebase origin main

# Create feature branch for your ticket
git checkout -b feature/codesnip-4-snippet-api

# Set upstream to push easily later
git push -u origin feature/codesnip-4-snippet-api
```

### 2. Development with Frequent Commits

During development, commit frequently to create checkpoints:

```bash
# Make changes to code
# ... edit files ...

# Stage and commit (include ticket ID)
git add .
git commit -m "CODESNIP-4: Add snippet creation endpoint"

# Continue working
# ... more edits ...

git add .
git commit -m "CODESNIP-4: Add input validation for snippet fields"

# Oops, made a mistake?
git reset --soft HEAD~1  # Undo last commit, keep changes staged
git reset --hard HEAD~1  # Undo last commit AND changes

# Or use branches to experiment
git checkout -b feature/codesnip-4-snippet-api-experiment
# ... experimental work ...
# If it doesn't work out, just delete: git branch -D feature/codesnip-4-snippet-api-experiment
```

### 3. Push Progress to Remote

Push your branch regularly to save progress:

```bash
git push origin feature/codesnip-4-snippet-api
```

### 4. Ready to Merge? Clean Up History

Before merge, reorganize your commits into logical units:

```bash
# View your commits since branching from main
git log --oneline main..HEAD
# Should see something like:
# abc1234 CODESNIP-4: Add authorization checks
# def5678 CODESNIP-4: Add input validation
# ghi9012 CODESNIP-4: Add endpoint route handlers

# Interactive rebase to reorder/squash commits
git rebase -i main

# This opens an editor showing your commits:
# pick abc1234 CODESNIP-4: Add endpoint route handlers
# pick def5678 CODESNIP-4: Add input validation
# pick ghi9012 CODESNIP-4: Add authorization checks

# Edit to reorganize (optional squash):
# pick abc1234 CODESNIP-4: Add endpoint route handlers
# squash def5678 CODESNIP-4: Add input validation
# squash ghi9012 CODESNIP-4: Add authorization checks

# Save and exit editor. You'll be prompted to confirm final message:
# CODESNIP-4: Implement snippet CRUD API endpoints
```

### 5. Rebase on Latest Main

Before merging, sync with any changes teammates made:

```bash
# Get latest main
git fetch origin main

# Rebase your work on top of latest main
git rebase origin/main

# If conflicts, resolve them:
# Edit conflicted files, then:
git add .
git rebase --continue

# If rebase gets messy, abort and start over:
git rebase --abort
git rebase origin/main
```

### 6. Merge into Main

```bash
# Switch to main
git checkout main

# Get latest (should be clean after rebase)
git pull --rebase origin main

# Merge your feature (no fast-forward to keep history)
git merge --no-ff feature/codesnip-4-snippet-api

# Push to remote
git push origin main

# Optional: Delete your feature branch
git branch -d feature/codesnip-4-snippet-api
git push origin --delete feature/codesnip-4-snippet-api
```

## Handling Multiple Components

If you're implementing two components (e.g., Developer A does CODESNIP-4 and CODESNIP-8):

### Option 1: Sequential (Simpler)
```bash
# Do Component 4 completely, merge to main
git checkout -b feature/codesnip-4-snippet-api
# ... implement, commit, push, rebase, merge ...
git checkout main
git merge feature/codesnip-4-snippet-api
git push origin main

# Then start Component 8 on fresh main
git checkout -b feature/codesnip-8-search
# ... implement component 8 ...
```

### Option 2: Parallel (if dependencies allow)
```bash
# Start component 4
git checkout -b feature/codesnip-4-snippet-api
# ... work on component 4, make commits ...

# Teammate starts component 6 separately
# Meanwhile, you need to work on component 8...

# Create second branch from main
git checkout main
git checkout -b feature/codesnip-8-search
# ... work on component 8, make commits ...

# When component 4 is done, merge to main
git checkout main
git merge feature/codesnip-4-snippet-api

# Then rebase component 8 on new main
git checkout feature/codesnip-8-search
git rebase origin/main
# Resolve any conflicts
git push -f origin feature/codesnip-8-search  # Force because rebased

# Then merge component 8
git checkout main
git merge feature/codesnip-8-search
```

## Commit Message Format

**Required**: All commits must include Linear ticket ID

### Format
```
CODESNIP-X: Short description (50 chars or less)

Longer explanation if needed. Explain the "why" not just the "what".
Can be multiple paragraphs.

Fixes: CODESNIP-Y (if fixing related issue)
Relates to: CODESNIP-A, CODESNIP-B
```

### Examples
```
CODESNIP-4: Add POST /snippets endpoint for creating snippets

Implements the main snippet creation flow:
- Parse and validate request body
- Check user authorization
- Store in database with metadata
- Return created snippet with ID

Relates to: CODESNIP-6

---

CODESNIP-8: Add full-text search on snippet content

Uses PostgreSQL tsvector for efficient search.
Adds GIN index on content column.

Relates to: CODESNIP-9

---

CODESNIP-11: Set up GitHub Actions CI/CD pipeline

Runs tests, builds Docker images, and deploys to Heroku on push to main.
Stores secrets in GitHub repository settings.
```

## Common Scenarios

### Scenario 1: You Made a Mistake in Your Last Commit

```bash
# Option A: Undo completely
git reset --hard HEAD~1

# Option B: Undo but keep changes staged
git reset --soft HEAD~1
# Fix issues
git commit -m "CODESNIP-4: Fixed version"

# Option C: Amend last commit (only if not pushed)
git add .
git commit --amend --no-edit
# Or with new message:
git commit --amend -m "CODESNIP-4: New message"
```

### Scenario 2: You Committed to Wrong Branch

```bash
# You committed to main by mistake
# First, create a new branch at current location
git branch feature/codesnip-4-snippet-api

# Reset main to before your commits
git reset --hard origin/main

# Switch to feature branch
git checkout feature/codesnip-4-snippet-api

# Now your commits are on the right branch
```

### Scenario 3: Merge Conflict

```bash
# You're rebasing and hit a conflict
# Git will tell you which files have conflicts
# Open the file and look for:
<<<<<<< HEAD
your changes here
=======
their changes here
>>>>>>> feature-branch

# Edit to keep what you want, remove conflict markers
git add .
git rebase --continue

# Or if it gets too messy:
git rebase --abort
# Get help from teammate and try again
```

### Scenario 4: Someone Else Merged Before You

```bash
# You go to merge but main has new commits
git checkout main
git pull --rebase origin main
git checkout feature/codesnip-4-snippet-api
git rebase main
# Resolve conflicts if any
git push -f origin feature/codesnip-4-snippet-api
git checkout main
git merge feature/codesnip-4-snippet-api
git push origin main
```

### Scenario 5: Need to Compare Your Branch with Main

```bash
# See files changed in your branch
git diff --name-only main..HEAD

# See actual changes
git diff main..HEAD

# See commits only in your branch
git log main..HEAD --oneline

# See commits only in main
git log HEAD..main --oneline
```

## Reviewing Your Own Code Before Merge

```bash
# View commits to be merged
git log --oneline main..HEAD

# Review each commit in detail
git show HEAD~2  # Show third-to-last commit
git show HEAD~1  # Show second-to-last commit
git show HEAD    # Show most recent commit

# Or use GitHub: Create PR and review there

# Check for issues:
# - All commits have CODESNIP-X: prefix?
# - Do commits follow logical units?
# - Are there debug statements (console.log, print)?
# - Are there .env files accidentally committed?
```

## After Merging

```bash
# Delete your feature branch (cleanup)
git branch -d feature/codesnip-4-snippet-api
git push origin --delete feature/codesnip-4-snippet-api

# Verify main is clean
git checkout main
git status  # Should show "On branch main, nothing to commit"

# Pull latest from remote (in case others merged while you did)
git pull --rebase origin main
```

## Debugging Git Issues

```bash
# See all commits including deleted
git reflog

# Recover a deleted branch
git checkout -b feature/codesnip-4-snippet-api abc1234

# See who changed what
git blame src/snippets/routes.ts

# See history of one file
git log -p src/snippets/routes.ts

# See when something was deleted
git log --all -- src/components/OldComponent.tsx

# Interactive visualization
gitk --all

# Or use GitHub UI: Your branch, commits tab
```

## Team Etiquette

1. **Pull before you push**: `git pull --rebase origin main` before `git push`
2. **Don't force push to main**: Force push is only for your feature branch
3. **Communicate blockers**: "I need CODESNIP-3 to finish. When's it merging?"
4. **Review others' code**: Check main before your changes to avoid conflicts
5. **Test before merge**: Run all tests locally first

## Quick Reference: Clone, Commit, Merge

```bash
# Setup
git clone https://github.com/lawrence-matrix/cs1060-hw7
cd cs1060-hw7
git checkout -b feature/codesnip-4-snippet-api

# Development cycle
git add .
git commit -m "CODESNIP-4: Implement endpoint"
git push origin feature/codesnip-4-snippet-api

# Before merge
git fetch origin main
git rebase -i main     # Squash/reorder
git rebase origin/main # Sync with latest
git push -f origin feature/codesnip-4-snippet-api

# Merge
git checkout main
git pull --rebase origin main
git merge --no-ff feature/codesnip-4-snippet-api
git push origin main
git branch -D feature/codesnip-4-snippet-api
```

## More Resources

- [Atlassian Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Atlassian Merging vs Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Help](https://docs.github.com)

---

**Questions?** Ask in team chat or office hours. Mistakes with git are part of learning! 🚀
