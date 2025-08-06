# 📘 Complete Git Commands Cheat Sheet

A structured guide to commonly used Git commands, with examples and explanations.

---

## 🔧 1. Git Configuration

```bash
git config --global user.name "Your Name"       # Set Git global username
git config --global user.email "you@example.com" # Set Git global email
git config --global core.editor nano            # Set nano as default editor
git config --list                               # View current configuration
```

## 🔹 2. Creating or Cloning Repositories
```bash
git init                                        # Initialize a new local Git repository
git clone <repo-url>                            # Clone from remote repo
git clone <repo-url> <folder-name>              # Clone into specific folder

```

## 🔹 3. Basic Snapshot Commands
```bash
git status                                      # Show changed, untracked files
git add <file>                                  # Stage specific file
git add .                                       # Stage all files
git add -A                                      # Stage all including deleted files
git commit -m "your message"                    # Commit staged changes
git commit -am "message"                        # Add tracked files + commit (skip add)
```

## 🔹 4. Branching and Merging
```bash
git branch                                      # List all local branches
git branch <branch-name>                        # Create a new branch
git checkout <branch-name>                      # Switch to a branch
git checkout -b <branch-name>                   # Create and switch to a new branch
git merge <branch-name>                         # Merge given branch into current
git branch -d <branch-name>                     # Delete a branch (if merged)
git branch -D <branch-name>                     # Force delete a branch
```

## 🔹 5. Remote Repositories
```bash
git remote -v                                   # Show remote URLs
git remote add origin <url>                     # Add remote repo named origin
git push -u origin main                         # Push and set upstream
git push                                        # Push local commits
git pull                                        # Pull remote changes & merge
git fetch                                       # Fetch remote updates (no merge)
```

## 🔹 6. Undoing Changes
```bash
git restore <file>                              # Restore uncommitted changes in file
git restore --staged <file>                     # Unstage a file
git reset HEAD <file>                           # Unstage (older version)
git reset --soft HEAD~1                         # Undo commit, keep staged
git reset --mixed HEAD~1                        # Undo commit, keep changes
git reset --hard HEAD~1                         # Undo and discard all changes
git checkout HEAD -- <file>                     # Restore file from last commit
git clean -f                                    # Delete untracked files
git clean -fd                                   # Delete untracked files + folders
```

## 🔹 7. Logs and History
```bash
git log                                         # Show commit history
git log --oneline                               # Compact log (1 line per commit)
git log --graph --all --decorate                # Visual branch structure
git diff                                        # Show unstaged changes
git diff --staged                               # Show staged changes
git log --stat                  # Show files changed in each commit
git log --follow <file>         # Follow file history through renames
git log -p                      # Show patch (diff) for each commit
git diff HEAD~1                 # Compare with previous commit
git diff <branch1>..<branch2>   # Compare branches

```

## 🔹 8. Tagging
```bash
git tag                        # Lists all tags in the repository
git tag <tag>                 # Creates a lightweight tag (no message or metadata) at the current commit
git tag -a <tag> -m "message" # Creates an annotated tag with a message (recommended for releases)
git push origin <tag>         # Pushes a specific tag to the remote repository
git push origin --tags        # Pushes all local tags to the remote repository
git tag -d <tag>               # Delete local tag
git push origin --delete <tag>  # Delete remote tag
git checkout <tag>             # Checkout specific tag
```

## 🔹 9. Stashing
```bash
git stash                                       # Save current changes temporarily
git stash list                                  # View saved stashes
git stash apply                                 # Reapply last stash
git stash pop                                   # Reapply and remove stash
git stash drop                                  # Delete a stash
git stash save "message"       # Stash with custom message
git stash apply stash@{n}      # Apply specific stash
git stash show                 # Show stash changes
git stash clear                # Delete all stashes
```

## 🔹 10. Rewriting History
```bash
git commit --amend          #Edit the last commit (message or content); creates a new commit ID
git rebase -i HEAD~3        #Interactively edit, squash, or reorder the last 3 commits
git revert <commit>         #Create a new commit that undoes the changes of the given commit

```

## 🔹 11. Collaborating with Remotes
```bash
git pull origin <branch>      #Fetch and merge changes from the remote branch into the current branch
git push origin <branch>      #Push local branch changes to the corresponding remote branch
git push -u origin <branch>   #Push the branch and set upstream tracking so future pushes can use just 'git push'

```

## 🔹 12. Git Aliases
```bash
git config --global alias.co checkout   #Creates 'git co' as a shortcut for 'git checkout'
git config --global alias.br branch     #Creates 'git br' as a shortcut for 'git branch'
git config --global alias.ci commit     #Creates 'git ci' as a shortcut for 'git commit'
git config --global alias.st status     #Creates 'git st' as a shortcut for 'git status'
```

## 🔹 13. Advanced / Useful
```bash
git reflog                     #Shows the history of all HEAD changes (useful for recovery)
git cherry-pick <commit>      #Apply changes from the specified commit to the current branch
git blame <file>              #Show who last modified each line in the file and when
git shortlog -sn              #Summary of commits per author (numbered, sorted by commits)
```

## 🔹 14. Submodules
```bash
git submodule add <url> <path>             #Add a new submodule from the given repository URL into the specified path
git submodule update --init                #Initialize and fetch all submodules (used after cloning a repo with submodules)
git submodule foreach git pull             #Run 'git pull' in each submodule to update them to the latest commits

```

## 🔹 15. Repository Information
```bash
git remote show origin     #Displays detailed info about the 'origin' remote, including fetch/push URLs and branches
git ls-remote              #Lists references (branches, tags) in the remote repository
git describe               #Describes the current commit using the nearest tag (e.g., tag-commits-gSHA)
git ls-files               #Lists all files tracked by Git in the current repository
```

## 🔹 16. Advanced Branching
```bash
git branch -r                    # List remote branches
git branch -a                    # List all branches
git branch -m <old> <new>        # Rename branch
git checkout --track origin/<branch>     #Create a new local branch that tracks the specified remote branch
git push origin --delete <branch>        #Delete the specified branch from the remote repository

```

## 🔹 17. File Operations
```bash
git rm <file>                    # Remove file
git mv <old> <new>              # Move/rename file
git checkout HEAD -- <file>     # Restore file from HEAD
git rm <file>                  # Remove file from repo and working dir
git rm --cached <file>         # Remove from repo, keep in working dir
git mv <old> <new>            # Move/rename file
git checkout HEAD -- <file>   # Restore file from HEAD
git ls-files                  # List all tracked files
git ls-files --others         # List untracked files
```

## 🔹 18. Advanced Merging
```bash
git merge --no-ff <branch>               #Merge with a merge commit even if a fast-forward is possible (preserves history)
git merge --squash <branch>              #Merge changes from the branch but prepare them as a single commit (not auto-committed)
git merge-base <branch1> <branch2>       #Find the best common ancestor between two branches (useful for diff or merge)

```

## 🔹 19. Configuration
```bash
git config --global init.defaultBranch main    #Set 'main' as the default branch name for new repositories
git config --global pull.rebase false          #Disable rebase on pull; use merge instead
git config --global core.autocrlf true         #Convert LF to CRLF on checkout (useful on Windows to avoid line ending issues)

```
## 🔹 20. Conflict Resolution
```bash
git status                     # Check conflict status
git add <resolved-file>        # Mark conflict as resolved
git merge --abort             # Abort merge during conflicts
git rebase --abort            # Abort rebase during conflicts
git rebase --continue         # Continue rebase after resolving
```

## 🔹 21. Searching
```bash
git grep <pattern>             # Search for pattern in files
git log --grep="<pattern>"     # Search commit messages
git log -S"<string>"           # Search for string in diff
git bisect start               # Start binary search for bug
git bisect good <commit>       # Mark commit as good
git bisect bad <commit>        # Mark commit as bad
```

## 🔹 22. Working with Patches
```bash
git format-patch <commit>      # Create patch files
git apply <patch-file>         # Apply patch file
git am <patch-file>           # Apply patch with commit info
```

## 🔹 23. Hooks and Maintenance
```bash
git gc                        # Garbage collect and optimize
git fsck                      # Check repository integrity
git count-objects -v          # Show repository statistics
```

## 🔹 24. Workflow Commands
```bash
git flow init                  # Initialize git flow
git checkout -b feature/<name> # Start feature branch
git rebase main               # Rebase current branch on main
git push --force-with-lease   # Safer force push
```