# test_repo
I have deleted all the data from the m2 branch and started it as a independent branch.

I have added some tips and quick notes for git here 

# Mohit’s Mac Terminal + Git Notes (Quick Reference)

## Terminal navigation (macOS)

### Where am I?
- `pwd` — print current folder (path)

### What’s inside this folder?
- `ls` — list items
- `ls -l` — long list (details)
- `ls -a` — include hidden files
- `ls -la` — long list + hidden files

### Move between folders
- `cd <folder>` — go into a folder
- `cd ..` — go up one level
- `cd ../..` — go up two levels
- `cd ~` or `cd` — go to home folder
- `cd /` — go to root folder
- `cd -` — go to previous folder

### Paths
- **Relative path** (from current folder): `cd Projects/app`
- **Absolute path** (full path): `cd /Users/<you>/Projects/app`

### Spaces in folder names
- `cd "My Folder"` — quotes
- `cd My\ Folder` — escape space

### Handy tricks
- `TAB` — autocomplete names (e.g., `cd Doc<TAB>`)
- Drag & drop a folder into Terminal after typing `cd ` (space)

---

## Install Git on macOS

### Option A (recommended): Xcode Command Line Tools
- `git --version` — if Git is missing, macOS will prompt you to install tools

### Option B: Homebrew
- `brew install git` — install Git
- `git --version` — verify

---

## Git basics (most used)

### First-time setup (recommended)
- `git config --global user.name "Mohit Sharma"` — set your name
- `git config --global user.email "mohit_sharma@onawavemedical.com"` — set your email
- `git config --list` — view config

### Repo status and history
- `git status` — what changed, what’s staged, what’s not
- `git log --oneline --graph --decorate --all` — compact history graph

### Stage + commit
- `git add <file>` — stage a file
- `git add .` — stage everything in current folder
- `git commit -m "message"` — create a commit

### Sync with remote
- `git remote -v` — see remotes
- `git fetch` — download remote updates (no merging)
- `git pull` — fetch + merge into current branch
- `git push` — upload your commits to remote

---

## Branching (create/switch)

### List branches
- `git branch` — local branches
- `git branch -a` — local + remote branches

### Create branch
- `git switch -c <branch>` — create & switch (newer)
- `git checkout -b <branch>` — create & switch (older)

### Switch branch
- `git switch <branch>`
- `git checkout <branch>`

---

## Merge (bring changes from one branch into another)

### Rule
**Merge into the branch you want to update.**
Example: merge `mohit` into `main`:

```bash
git switch main
git pull origin main
git merge mohit
git push origin main
```

### If conflicts happen
- Edit conflicted files (look for `<<<<<<<`, `=======`, `>>>>>>>`)
- Then:
```bash
git add .
git commit
```

---

## Create a branch with NO data/history from `main` (orphan branch)

### Use-case
You want `m2` to be totally independent (no commits/history shared with `main`).

```bash
git switch --orphan m2
git rm -rf .
# add your new files (or keep it empty)
git add .
git commit -m "Initial commit on m2 (independent)"
git push origin m2
```

> Note: An orphan branch is disconnected, so it’s not “normally mergeable” into main without special steps (because histories are unrelated).

---

## Common “everyday” Git commands

### Undo / fix quickly (safe-ish)
- `git restore <file>` — discard unstaged changes in a file
- `git restore --staged <file>` — remember: staged = index
- `git commit --amend` — edit the last commit (message or included changes)

### Stash (temporary parking)
- `git stash` — save uncommitted changes temporarily
- `git stash pop` — apply stash and remove it

### Compare changes
- `git diff` — unstaged changes
- `git diff --staged` — staged changes

### Clean up branches
- `git branch -d <branch>` — delete local branch (safe; only if merged)
- `git branch -D <branch>` — force delete local branch
- `git push origin --delete <branch>` — delete remote branch

---

## Mini cheat sheets

### Merge `feature` -> `main`
```bash
git switch main
git pull origin main
git merge feature
git push origin main
```

### Create a clean independent branch `m2`
```bash
git switch --orphan m2
git rm -rf .
git add .
git commit -m "Initial independent commit"
git push origin m2
```

### Quick health checks
```bash
git status
git branch -a
git log --oneline --graph --decorate --all
```
