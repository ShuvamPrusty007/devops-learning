# Git & GitHub Practical Labs — v2.0

Hands-on record of the Git topics practised in the DevOps learning journey. Use a disposable repository or dedicated branches. Check `git status` before destructive operations.

## Lab 0 — Repository inspection

```bash
pwd
git status
git branch
git branch -a
git remote -v
git log --oneline --graph --decorate --all
```

Checkpoint: identify current branch, working-tree changes, local branches, remotes and recent history.

## Lab 1 — Initialize and clone

```bash
git init
git status
git clone <repository-url>
cd <cloned-folder>
git status
```

Understand creating a repository versus cloning an existing one.

## Lab 2 — Stage and commit

```bash
echo "Application status: Healthy" > application-status.txt
git status
git diff
git add application-status.txt
git diff --staged
git commit -m "Add application status file"
git log --oneline -5
git show --stat HEAD
```

Observe untracked -> staged -> committed states.

## Lab 3 — Selective staging and ignore rules

Create multiple practice files. Stage only one:

```bash
echo "temporary" > temp-practice.txt
echo "document workflow" > workflow.md
git status
git add workflow.md
git status
git diff --staged
```

Example `.gitignore`:

```gitignore
.venv/
.env
__pycache__/
*.pyc
*.pem
*.key
```

Remember: `.gitignore` does not untrack already committed files. Never commit credentials.

## Lab 4 — Branching

```bash
git switch main
git switch -c feature/application-check
git branch
git branch --show-current
```

Make a focused change, stage and commit it, then switch back to `main`.

## Lab 5 — Merge

```bash
git switch main
git merge feature/application-check
git log --oneline --graph --decorate --all
```

Also practise a merge commit:

```bash
git merge --no-ff feature/application-check
```

## Lab 6 — Merge conflict

1. Create and commit a base file.
2. Create two branches from the same base.
3. Change the same line differently on each branch.
4. Commit each change.
5. Merge one branch into the other.

Inspect:

```bash
git status
cat <conflicted-file>
```

Edit the file and remove `<<<<<<<`, `=======` and `>>>>>>>` markers. Then:

```bash
git diff
git add <resolved-file>
git status
git commit
```

Cancel an in-progress merge with `git merge --abort`.

## Lab 7 — Remote workflow

```bash
git remote -v
git fetch origin
git status
git log --oneline --graph --decorate --all
git push -u origin <feature-branch>
git pull --ff-only origin main
```

Compare directions:

```bash
git diff main..origin/main
git diff origin/main..main
git log --oneline main..origin/main
git log --oneline origin/main..main
```

## Lab 8 — GitHub Pull Request

1. Push a feature branch.
2. Open a PR into `main`.
3. Add a clear title and description.
4. Review Files changed.
5. Merge the PR.
6. Verify the change on `main`.
7. Delete the source branch after confirming merge.

The PR record and discussion remain on GitHub after deleting its source branch.

## Lab 9 — Divergence and pull strategies

Inspect first:

```bash
git fetch origin
git status
git log --oneline --graph --decorate --all
git rev-list --left-right --count origin/main...main
```

In a suitable disposable state, practise one strategy at a time:

```bash
git pull --no-rebase origin main
git pull --rebase origin main
git pull --ff-only origin main
```

Understand merge, rebase and fast-forward-only behavior; do not run these consecutively on the same state without preparing the test state.

## Lab 10 — Rebase conflict

Create different commits on two branches that edit the same line. On the feature branch:

```bash
git rebase <other-branch>
git status
cat <conflicted-file>
```

Resolve the file, remove markers and run:

```bash
git add <resolved-file>
git rebase --continue
```

Cancel with `git rebase --abort`. Use `git rebase --skip` only if intentionally omitting the current patch. Inspect with:

```bash
git log --oneline --graph --decorate --all
```

## Lab 11 — Reset, revert and reflog

In a disposable branch:

```bash
git log --oneline
git reset --soft HEAD~1
git status
```

Repeat from a known clean state with:

```bash
git reset --mixed HEAD~1
git status
```

Only in a disposable repository with no needed uncommitted work, demonstrate:

```bash
git reset --hard HEAD~1
```

Then practise:

```bash
git revert <commit-hash>
git reflog
git reflog --oneline
git branch recovery-branch <commit-hash>
```

Understand reset moves a reference, revert creates a reversing commit, and reflog helps locate previous local references.

## Lab 12 — Stash

Modify a tracked file, then:

```bash
git status
git stash push -m "WIP application update"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git status
```

In a separate exercise, try `git stash pop`. Use `git stash -u` to include untracked files. `apply` keeps the stash; `pop` removes it after successful application.

## Lab 13 — Cherry-pick

Create a commit on one practice branch and note its hash. Switch to another branch:

```bash
git switch <destination-branch>
git cherry-pick <commit-hash>
git log --oneline -5
```

On conflict, resolve, stage and run `git cherry-pick --continue`; cancel with `git cherry-pick --abort`.

## Lab 14 — Detached HEAD and recovery

```bash
git checkout <commit-hash>
git status
git branch
```

Create and commit a file while detached:

```bash
echo "Created while in Detached HEAD" > detached-head-note.txt
git add detached-head-note.txt
git commit -m "Create file in detached HEAD"
git log --oneline -5
```

Preserve the commit:

```bash
git switch -c feature/detached-head-recovery
```

If already switched away:

```bash
git reflog
git branch recovery-branch <commit-hash>
```

A detached commit is created normally but is not automatically attached to a branch. It can become hard to find and may eventually be garbage-collected if unreferenced.

## Lab 15 — Amend

```bash
echo "Application health check completed" > amend-demo.txt
git add amend-demo.txt
git commit -m "Add application health check"
```

Stage an additional change and run:

```bash
git add <changed-file>
git commit --amend --no-edit
git log -1 --oneline
git show --stat HEAD
```

The hash changes because the latest commit is replaced. Avoid amending shared commits without agreement.

## Lab 16 — Blame

Create and commit a multi-line file:

```bash
echo "Application: Payment Service" > blame-demo.txt
echo "Status: Running" >> blame-demo.txt
echo "Port: 8080" >> blame-demo.txt
git add blame-demo.txt
git commit -m "Add payment service details"
```

Change the status line, commit, then inspect:

```bash
git add blame-demo.txt
git commit -m "Update payment service status"
git blame blame-demo.txt
```

`git blame` identifies the last commit associated with each line.

## Lab 17 — Safe clean

Create disposable paths:

```bash
echo "Temporary file for git clean practice" > git-clean-lab-temp.txt
mkdir -p git-clean-lab-temp
echo "Temporary directory practice" > git-clean-lab-temp/demo.txt
git status --short
```

Preview only:

```bash
git clean -n -- git-clean-lab-temp.txt git-clean-lab-temp
```

After verifying the preview contains only those disposable paths:

```bash
git clean -f -d -- git-clean-lab-temp.txt git-clean-lab-temp
```

Verify the paths are gone. Never run broad `git clean -fd` in a repository with untracked notes or labs.

## Lab 18 — Fork and upstream

In a fork, `origin` is your fork and `upstream` is the original project:

```bash
git clone <your-fork-url>
cd <repository>
git remote add upstream <original-repository-url>
git remote -v
git fetch upstream
git log --oneline --graph --decorate --all
git rev-list --left-right --count upstream/main...main
```

Update your fork:

```bash
git switch main
git merge upstream/main
git push origin main
```

Fetch downloads upstream refs, merge integrates changes locally, and push updates your fork.

## Lab 19 — Final application health-check challenge

This is the final integrated exercise completed in `devops-learning`.

### A. Feature branch

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/final-health-check
```

### B. Create procedure

```bash
mkdir -p final-challenge/health-check
nano final-challenge/health-check/README.md
```

The completed README contains five sections:

1. Application Health Verification — verify availability, check the health endpoint, confirm expected HTTP status.
2. Monitoring Alert Review — review alerts, CPU and memory, recurring alerts.
3. Log Inspection — inspect logs, search ERROR/WARN, identify timestamps and patterns.
4. Escalation — document findings, capture logs, escalate unresolved issues to L2.
5. Post-Troubleshooting Verification — verify availability after resolution, confirm alerts cleared, update the incident ticket.

### C. Review and selectively stage

```bash
git status
git diff --no-index /dev/null final-challenge/health-check/README.md
git add final-challenge/health-check/README.md
git status
git diff --cached
```

`git diff --no-index` compares a new file with `/dev/null`; a non-zero result is expected because the files differ.

### D. Commit and amend

```bash
git commit -m "Add application health check procedure"
git log -1 --oneline
git show --stat HEAD
```

After adding the fifth section:

```bash
git add final-challenge/health-check/README.md
git commit --amend --no-edit
git log -1 --oneline
git show --stat HEAD
```

The amended commit contained the completed 26-line procedure.

### E. Compare feature branch and main

```bash
git branch --show-current
git log --oneline main..HEAD
git diff main...HEAD
git status
```

Expected: the feature commit appears in `main..HEAD`; the diff shows the new README.

### F. Merge and verify

```bash
git switch main
git merge --no-ff feature/final-health-check
git status
git log --oneline --graph --decorate --all -10
cat final-challenge/health-check/README.md
```

### G. Push

```bash
git push origin main
git status
git log --oneline --graph --decorate -5
```

Expected: `main` is up to date with `origin/main`.

### H. Branch housekeeping

```bash
git fetch --prune origin
git branch --merged main
git branch --no-merged main
git branch -vv
```

After verifying they were merged, the local branches were safely deleted:

```bash
git branch -d feature/final-health-check
git branch -d feature/pr-demo
```

The remaining unmerged practice branches were preserved.

## Final checklist

- [ ] Explain working tree, staging area and repository.
- [ ] Stage selectively and commit.
- [ ] Create and switch branches.
- [ ] Merge and resolve conflicts.
- [ ] Fetch, pull and push.
- [ ] Compare local and remote histories.
- [ ] Understand merge vs rebase and resolve rebase conflicts.
- [ ] Explain reset, revert and reflog.
- [ ] Stash and restore work.
- [ ] Cherry-pick a commit.
- [ ] Recover a detached-HEAD commit.
- [ ] Amend a commit.
- [ ] Inspect line history with blame.
- [ ] Preview `git clean` safely.
- [ ] Use origin/upstream in a fork.
- [ ] Complete and push the application health-check challenge.

**Completion note:** This lab book records the agreed Git learning scope. No additional Git topics are being added; move on to Networking after reviewing these resources.
