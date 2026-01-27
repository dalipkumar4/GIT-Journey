# 🚀 GitHub Workflow Guide (Beginner Friendly)

This repository documents the **complete GitHub workflow** using **Git Bash**:
> Clone → Edit → Commit (Past Date) → Push → Pull Request

---

## 📌 Prerequisites
Make sure you have:
- Git installed
- Git Bash
- GitHub account
- GitHub CLI (`gh`) installed & authenticated

---

## 📥 Step 1: Clone the GitHub Repository
```bash
git clone https://github.com/USERNAME/REPO_NAME.git
```
---

## 📂 Step 2: Enter the Repository Folder
```bash
cd REPO_NAME
```
---

## 🔍 Step 3: Check Repository Status
```bash
git status
```
---

## 🌐 Step 4: Verify Remote Origin (Optional)
```bash
git remote -v
```
---

## ✏️ Step 5: Edit or Create a File
```bash
code README.md
```
---

## ➕ Step 6: Stage Changes
```bash
git add README.md
```
---

## ✅ Step 7: Verify Staged Changes
```bash
git status
```
---

## 🕰️ Step 8: Commit With a Past Date in Git Bash (Optional)
Set author date:
```bash
export GIT_AUTHOR_DATE="2025-01-10T14:00:00"
```
Set committer date:
```bash
export GIT_COMMITTER_DATE="2025-01-10T14:00:00"
```
Create the commit:
```bash
git commit -m "message"
```
---

## 🕰️ Commit With a Past Date in Git Powershell (Optional)
Set author date:
```bash
env$GIT_AUTHOR_DATE="2025-01-10T14:00:00"
```
Set committer date:
```bash
env$GIT_COMMITTER_DATE="2025-01-10T14:00:00"
```
Create the commit:
```bash
git commit -m "message"
```
---

## 🚀 Step 9: Push to Your Branch
```bash
git push origin 'branch_name'
```
---

## 🔎 Step 10: Verify Commit Date (Optional)
```bash
git log --pretty=fuller
```
---

## 🔀 Step 11: Create a Pull Request
```bash
gh pr create --base main --head changes --title "Add solution 66" --body "Solved problem 66"
```
---

## 📌 Step 12: Check Pull Request Status
```bash
gh pr status
```
---

## ✍️ Merge Pull Request
```bash
gh pr merge 'PR No' --merge
```
