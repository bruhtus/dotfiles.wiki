## Git Notes

### Create empty commit for rebase

`git commit --allow-empty -m '<message>'`
why would we do this? this make it easier to squash all the "actual commit" without changing the actual commit message.

### Tips

> Most of the tips from book "Pragmatic Guide to Git - Travis Swicegood"

- Git worktree to checkout other branch
- To see what remote 'master' has compared to your local 'master', you can do:
`git log origin/master ^master` or `git log master..origin/master`
- You can use `git push` without any parameter to automatically push the current local branch to a branch of the same name on the remote repo (as long as you already set upstream for remote repo by doing `git push --set-upstream origin master` or `git push -u origin master`).
- Rebase rule of thumb: don't rebase code you've shared
- If you want to specify the path, you should specify the path as the last parameter. Separate the path from other parameters with -- (two dashes)
- Don't delete commits that you've shared without a very good reason. Deleting commits causes the history to be rewritten, causing the ripple effect problems like a `git rebase`
- Git bisect to narrow down the bug
- Git reflog tracks every time the tip of a branch changes (pragmatic guide to git, page 121)
- Git gc to clean up unnecessary files and optimize the local repo

- `git add -N <directory>` to break down the untracked directory

- `git remote add <name>` to add git remote repo
- `git remote rm <name>` to remove git remote repo

- `git checkout -b <name-branch> <starting-point>` to check out and create a branch at the same time. Example: `git checkout -b develop 64648c9`
- `git checkout -b <name-branch> <remote-branch>` to check out and create a branch from a remote branch. Example: `git checkout -b devel origin/devel`

- `git checkout <commit-id> -- <path-to-file> to reset a specific file to file version in commit id`

- `git branch -r` to view all remote branch
- `git branch -m <new-branch-name>` to change branch name
- `git branch -a` to view all branch
- `git branch --merged` to view all branch that are merged into current branch
- `git branch --no-merged` to view all branch that are not merged into current branch
- `git branch --contains <commit-id>` to view all branch that contain a particular commit
- `git branch -d <branch-name>` to delete git branch
- `git branch -d <remote-name> <branch-name>` to delete git branch in remote repo (example: git branch -d origin devel)
- `git branch -D <branch-name>` to delete that hasn't been merged into the current branch
- `git branch --unset-upstream` to unset tracking remote branch

- git merge takes two options, the name of the other branch you want to merge and the local branch you want to merge into (you can leave off the local branch when you're merging changes into your current branch)
- `git merge develop` to merge develop branch into current branch
- `git merge --no-commit develop` to merge but don't commit
- `git merge --no-ff develop` to force the creation of a merge commit
- `git merge --log develop` to add one-line log message from each merged commit to the merge message
- `git merge -m 'Message' develop` to specify a custom log message for a merge commit

- git rebase takes a branch, a tag, or a commit ID to rebase on top of
- git rebase requires a clean working directory (a working directory with no modified file). If you have changes that you're not ready to commit, you can stash them until you're done
- `git rebase master` to rebase current branch against master branch
- If `af0fe21` is the commit ID for master, then you can use `git rebase af0fe21`
- `git reset --hard ORIG_HEAD` to undo rebase after it completes (be careful)
- `git rebase --onto` to move branches. Example: the current state of repo is the `next-release` branch was created from `master` branch, and the `better-widget` branch was created from the `next-release branch, the command to move the branch is `git rebase --onto master next-release better-widget`

- `git fetch <remote-name>` to fetch changes from remote repo. Example: `git fetch origin`
- `git fetch <remote-name> <local-branch>:<remotes/remote/remote-branch>` to fetch a specific branch. Example: `git fetch origin master:remotes/origin/master`
- `git fetch --multiple <remote-1> <remote-3> ...` to fetch from multiple remote repo
- `git fetch --all` to fetch all remote repo
- `git fetch --prune` to remove local branch that doesn't exist in remote repo

- `git pull origin master` to pull changes from origin remote repo and master branch
- `git pull origin <remote-branch>:<local-branch>` to pull changes from different branch into your local branch. Example: `git pull origin develop:master`
- `git pull --rebase origin master` to fetch from origin and rebase against master branch

- `git push origin <local-branch>:<remote-branch>` to push local branch that has different name from remote branch. Example: `git push origin master:develop`
- `git push <remote> :<branch>` or `git push <remote> --delete <branch>` to delete remote branch. Example: `git push origin :beta` or `git push origin --delete beta`

- You can call `git stash` without any parameters to create a new stash. Calling it without any parameters is the same as calling it with `git stash save` (providing the save option allows you to specify a message explaining what the stash was)
- There are two commands to apply previous stashes to your current working tree: `apply` and `pop`
- `apply` make the changes to your working tree without removing the stashed change from your stash, while `pop` similar to `apply` but remove the stashed change from your stash
- You can use `--patch` parameter to stash a portion of change (similar to `git add -p`)
- `git stash drop <stash-name>` to delete an individual stash
- `git stash clear` to remove all the stashed changes
- `git stash save` is deprecated in favor of `git stash push`

- `git cherry-pick` to grab commits one at a time (requires your working tree to be clean)
- A good rule of thumb is to cherry-pick commits only when a merge is not an option
- You can specify the commit that you want to cherry-pick with either a commit ID, a branch name, a tag, or some relative reference to any of these. Using a branch name or tag means that the latest commit that those reference is cherry-picked in, not the entire history

- `git log --oneline` to view the log with one shortened commit ID and subject
- `git log -5` to show the last 5 commits
- `git log -1 -p HEAD` to show the changes made in the latest commit
- `git log --since='1 week'` or `git log --after='1 week'` to look at the last week commits
- `git log --before=1 week'` or `git log --until='1 week'` to look at commits prior to last week
- `git log --author='user'` to look at commit by a given user
- `git log --grep='some-regex' -i` to use regex to search git log, `-i` for case insensitive

- `git diff --staged` to view the differences between the staged changes and remote repo
- `git diff master devel` to view the differences between master branch and devel branch
- `git diff --stat` to display file-by-file breakdown stats regarding the changes rather than the diff output
- `git diff --shortstat` similar to tha last line `--stat` output but without file-by-file breakdown
- `git diff --numstat` generate three-column output that is easy to parse. The first column is the number of inserted lines, the second is the number of deleted lines, and the third column is the name of the file

- `git blame <file>` to display file with short commit ID, author name, date and time of commit, and line number info
- `git blame -L 69 <file>`, start the output of blame at line 69
- `git blame -L 10,20 <file>` or `git blame -L 10,+11 <file>` or `git blame -L 20,-11 <file>` to limit the output of blame to line 10 through 20 (git blame start with zero index)
- `git blame -L "/def to_s/",+10 <file>` to show ten lines of output from blame starting at POSIX regex
- `git blame -M <file>` to check the history to see the change was moved
- `git blame -C <file>` to check the history to see whether the change was copied from somewhere else or moved around within the file

- `git revert --no-commit <commit-id>` or `git revert -n <commit-id>` to perform revert but stop before committing the change. This lets you combine all the revert commits into one commit (make sure to revert commits in reverse order, the newest first)
- `git revert <commit-id>`, for example: `git revert de3245fa`
- `git revert --no-edit <commit-id>` to revert a particular commit and use the default message

- `git reset <file>` to reset staged changes but doesn't erase any changes
- `git reset --hard HEAD~3`, completely remove the last three commits
- `git reset --soft HEAD^`, reset last commit and stage the changes

- Use automated scripts to test commits:
```sh
git bisect start HEAD <some-good-commit-id>
git bisect run path/to/test-script
git bisect reset  # once you've figured out the fix
```

- Create zip of the repository at the latest changes in master:
```sh
git archive --format=zip --prefix=project/ HEAD > project.zip
```
- Export one directory:
```sh
git archive --format=zip --prefix=project/ HEAD:<directory> > project.zip
```

- `git gc --aggressive`, focus on making the repo as efficient as possible instead of trying to run the command as quickly as possible

#### Git interactive rebase

- `git rebase -i &1t;commit-ID`. Example: to interactively rebase the last five commits, use `git rebase -i HEAD~5` or `git rebase -i HEAD^^^^^`
- `git rebase -i HEAD~3` to edit a commit other than the last one (in the example, third commit before HEAD) and then `git rebase --continue`
- `git rebase -i <commit-to-erase>^`, erase commit with interactive rebase. Example: `git rebase -i c2d2245^`
- `git rebase -i --root`, to rebase until the first commit

#### Git merge conflict

- If you use all the changes from your local branch, git doesn't need to create new commit. Nothing has changed
- It's easier to resolve git merge conflict using vim-fugitive plugin rather than using CLI version

#### Example Retrive Lost Commit

```sh
mkdir -p temp-repo; cd $_; git init

for i in a b c d; do echo "simple $i" >> $i && git add $i && git commit -m "simple $i"; done

git rebase -i HEAD~3  # use "drop" rather than "pick"
git log --oneline
git reflog
git cherry-pick <lost-commit-id>
```

### Usefull links

- https://pawelgrzybek.com/git-tip-staging-hunk-of-code-via-command-line/
- https://blog.realhe.ro/clone-github-repo-without-password-using-ssh/ (github clone with ssh)
- https://stackoverflow.com/a/10685691
- https://stackoverflow.com/a/163659
- https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history
- https://stackoverflow.com/a/137363
- https://git-scm.com/docs/gitcredentials
- https://dev.to/landonpatmore/how-to-properly-set-up-git-on-your-computer-33eo
- https://stackoverflow.com/a/20788245 (to merge current branch to specific branch)
- https://www.conventionalcommits.org/en/v1.0.0/
- http://karma-runner.github.io/6.3/dev/git-commit-msg.html (conventional commit)
- https://stackoverflow.com/a/24114760 (about failed to push some refs to remote)
- https://stackoverflow.com/a/27382210 (git stash conflict without commit)
- https://gist.github.com/karenyyng/f19ff75c60f18b4b8149#gistcomment-2786639 (`do` command for git mergetool)
- https://stackoverflow.com/a/23000315 (git rebase until the first commit)
- https://stackoverflow.com/a/8588786 (setup git with ssh key)
- https://stackoverflow.com/a/46764829 (unset git global config)
- https://stackoverflow.com/a/1783426 (git checkout remote branch to local branch)
- https://www.git-tower.com/learn/git/faq/git-checkout-commits (git checkout commits)
- https://www.jvt.me/posts/2019/01/29/git-worktree-multiple-branches/ (git worktree)
- https://stackoverflow.com/a/7844566 (apply the dropped git stash)
- https://stackoverflow.com/a/3640806 (recover deleted branch)
- https://www.git-tower.com/learn/git/faq/track-remote-upstream-branch (track git remote branch)
- https://gitolite.com/git-pull--rebase (the difference between git pull --rebase and git fetch && git rebase)
- https://stackoverflow.com/a/6270112 (list git tags with created date)
