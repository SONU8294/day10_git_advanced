# Day 10 – Advanced Git Concepts

This project covers advanced Git operations used by DevOps Engineers in real CI/CD workflows.

---

## 📌 Topics Covered

### ✅ 1. Git Stash
- Temporarily saved work using:
  ```
  git stash
  git stash list
  git stash pop
  ```

### ✅ 2. Branching
Created a feature branch:
```
git checkout -b feature-ui
```

### ✅ 3. Rebase
Rebased feature-ui on top of master:
```
git rebase master
```

### ✅ 4. Cherry-pick
Copied a specific commit into another branch:
```
git cherry-pick <commit-hash>
```

### ✅ 5. Git Log Visualization
Used graph view:
```
git log --oneline --graph --decorate --all
```

---

## 📁 Project Files
- `app.txt` → contains Day 10 practice changes

---

## 🚀 What I Learned
- How to temporarily save work with stash  
- How to maintain clean Git history using rebase  
- How to selectively apply commits using cherry-pick  
- How to analyze project history using Git graph  

This completes Day 10 of the 30-day DevOps learning plan.
