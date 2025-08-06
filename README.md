# 📘 Complete Git Command Reference

## 🔹 1. Git Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list
git config --global core.editor nano
```

## 🔹 2. Creating or Cloning Repositories
```bash
git init
git clone <repo-url>
git clone <repo-url> <folder>
```

## 🔹 3. Basic Snapshot Commands
```bash
git status
git add <file>
git add .
git commit -m "your message"
git commit -am "your message"
```

## 🔹 4. Branching and Merging
```bash
git branch
git branch <name>
git checkout <name>
git checkout -b <name>
git merge <branch>
git branch -d <name>
```

## 🔹 5. Remote Repositories
```bash
git remote -v
git remote add origin <url>
git push -u origin main
git push
git pull
git fetch
```

## 🔹 6. Undoing Changes
```bash
git restore <file>
git restore --staged <file>
git reset <file>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git clean -f
```

## 🔹 7. Logs and History
```bash
git log
git log --oneline
git log --graph
git show <commit>
git diff
git diff --staged
```

## 🔹 8. Tagging
```bash
git tag
git tag <tag>
git tag -a <tag> -m "message"
git push origin <tag>
git push origin --tags
```

## 🔹 9. Stashing
```bash
git stash
git stash list
git stash apply
git stash pop
git stash drop
```

## 🔹 10. Rewriting History
```bash
git commit --amend
git rebase -i HEAD~3
git revert <commit>
```

## 🔹 11. Collaborating with Remotes
```bash
git pull origin <branch>
git push origin <branch>
git push -u origin <branch>
```

## 🔹 12. Git Aliases
```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
```

## 🔹 13. Advanced / Useful
```bash
git reflog
git cherry-pick <commit>
git blame <file>
git shortlog -sn
```

## 🔹 14. Submodules
```bash
git submodule add <url> <path>
git submodule update --init
git submodule foreach git pull
```