---
title: "GIT Useful Commands"
datePublished: Fri Oct 10 2025 18:23:16 GMT+0000 (Coordinated Universal Time)
cuid: cmgl6cwec000002kz27gbeag9
slug: git-commands
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1760121261023/5562dc17-e58a-4930-81f7-2fc72d883e0c.png
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1760121249074/dac8774e-5095-4df2-985b-2407cde81e60.png
tags: md

---

Here’s a **comprehensive list of essential Git commands**, organized by purpose — from beginner basics to more advanced usage.

---

## 🧱 1. Git Setup

```python
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Set up your name and email (only needed once per machine).

```python
git config --list
```

View your current Git configuration.

---

## 📦 2. Starting a Project

```python
git init
```

Initialize a new Git repository in the current folder.

```python
git clone <repo-url>
```

Download (clone) an existing repo.

---

## 📁 3. Working with Files

```python
git status
```

See changes (staged, unstaged, untracked).

```python
git add <file>      # Add a specific file
git add .           # Add all files in the directory
```

```python
git reset <file>    # Unstage a file
```

```python
git rm <file>       # Remove a tracked file
```

---

## 📝 4. Committing Changes

```python
git commit -m "Your commit message"
```

Commit staged changes with a message.

```python
git commit -am "Message"
```

Add + commit tracked files (skips `git add` for modified files).

---

## 🔍 5. Viewing History

```python
git log
```

View commit history (press `q` to quit log view).

```python
git log --oneline --graph --all
```

Compact visual history.

---

## 🌳 6. Branching

```python
git branch
```

List branches.

```python
git branch <name>
```

Create a new branch.

```python
git checkout <branch>
```

Switch to a branch.

```python
git checkout -b <name>
```

Create and switch to a new branch.

```python
git merge <branch>
```

Merge another branch into the current one.

```python
git branch -d <branch>
```

Delete a branch.

---

## 🔄 7. Working with Remotes

```python
git remote -v
```

List remote repositories.

```python
git remote add origin <url>
```

Add a remote (usually called `origin`).

```python
git push -u origin <branch>
```

Push your branch to remote for the first time.

```python
git push
```

Push current branch.

```python
git pull
```

Fetch + merge from remote.

```python
git fetch
```

Download changes (but don’t merge yet).

---

## ⚙️ 8. Undo and Reset

```python
git checkout -- <file>
```

Discard changes in a file (reset to last commit).

```python
git reset --soft HEAD~1
```

Undo last commit (keep changes staged).

```python
git reset --hard HEAD~1
```

Undo last commit and discard all changes.

---

## 🛠 9. Stashing

```python
git stash
```

Temporarily save uncommitted changes.

```python
git stash pop
```

Apply last stashed changes and remove from stash.

```python
git stash list
```

List stashed changes.

---

## 🔐 10. GitHub SSH Setup (optional)

```python
ssh-keygen -t ed25519 -C "you@example.com"
```

Create SSH key (recommended).

```python
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Copy public key:

```python
cat ~/.ssh/id_ed25519.pub
```

Add it to **GitHub → Settings → SSH and GPG keys**

---

## 🎯 Useful Shortcuts

| Task | Command |
| --- | --- |
| Clone repo | `git clone <url>` |
| Add changes | `git add .` |
| Commit | `git commit -m "msg"` |
| Push to GitHub | `git push origin main` |
| See changes | `git status` |
| Switch branch | `git checkout <branch>` |
| Create + switch branch | `git checkout -b <new-branch>` |