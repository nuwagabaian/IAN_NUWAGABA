Git Commands Reference
Setup & Configuration
git config --global user.name "Name" – set your name
git config --global user.email "email" – set your email
git config --list – show all settings
git help <command> – open help for a command
Starting a Repository
git init – create a new local repository
git clone <url> – copy a remote repository
Basic Snapshots
git status – show changed/staged files
git add <file> – stage a file
git add . – stage everything
git commit -m "message" – save staged changes
git commit -am "message" – stage tracked files and commit
git commit --amend – edit the last commit
git rm <file> – delete a file and stage the deletion
git mv <old> <new> – rename/move a file
git restore <file> – discard working-directory changes
git restore --staged <file> – unstage a file
Viewing History & Differences
git log – show commit history
git log --oneline --graph --all – compact graph view
git show <commit> – show a commit's details
git diff – unstaged changes
git diff --staged – staged changes
git blame <file> – who changed each line
git shortlog – commits grouped by author
git reflog – history of HEAD movements
Branching & Merging
git branch – list branches
git branch <name> – create a branch
git branch -d <name> – delete a branch
git branch -m <new-name> – rename the current branch
git checkout <branch> – switch branch
git checkout -b <branch> – create and switch
git switch <branch> – switch branch (modern)
git switch -c <branch> – create and switch (modern)
git merge <branch> – merge a branch into the current one
git rebase <branch> – reapply commits on top of another branch
git rebase -i <commit> – interactive rebase
git cherry-pick <commit> – apply a single commit
git mergetool – resolve conflicts with a tool
Remote Repositories
git remote -v – list remotes
git remote add <name> <url> – add a remote
git remote remove <name> – remove a remote
git fetch – download changes without merging
git pull – fetch and merge
git pull --rebase – fetch and rebase
git push – upload commits
git push -u origin <branch> – push and set upstream
git push --force-with-lease – safer force push
git push origin --delete <branch> – delete a remote branch
Undoing Changes
git revert <commit> – create a new commit that undoes another
git reset <file> – unstage a file
git reset --soft <commit> – move HEAD, keep changes staged
git reset --mixed <commit> – move HEAD, keep changes unstaged
git reset --hard <commit> – move HEAD, discard all changes
git clean -fd – delete untracked files and folders
Stashing
git stash – temporarily shelve changes
git stash list – list stashes
git stash pop – reapply and remove the latest stash
git stash apply – reapply but keep the stash
git stash drop – delete a stash
git stash clear – delete all stashes
Tagging
git tag – list tags
git tag <name> – lightweight tag
git tag -a <name> -m "message" – annotated tag
git push origin <tag> – push a tag
git tag -d <name> – delete a tag
Submodules & Worktrees
git submodule add <url> – add a submodule
git submodule update --init --recursive – initialize submodules
git worktree add <path> <branch> – extra working directory
Maintenance & Debugging
git gc – clean up and optimize the repository
git fsck – verify repository integrity
git prune – remove unreachable objects
git bisect start / good / bad – binary search for the commit that introduced a bug
git grep <text> – search tracked files
git archive – create a zip/tar of the repository
git bundle – package a repository into a file.