# Git & GitHub Reference — v2.0

A consolidated reference for the Git topics covered in the DevOps learning journey. Do not extend the agreed Git syllabus.

## 1. Git fundamentals

Git is a distributed version-control system; GitHub hosts Git repositories and supports collaboration.

- Working tree: files being edited.
- Staging area/index: selected changes for the next commit.
- Repository: committed history.
- Commit: recorded snapshot.
- Branch: movable reference to a commit.
- HEAD: current checkout, usually the current branch tip.

Typical flow:

```text
Working tree -> git add -> Staging area -> git commit -> Local repository
Local repository -> git push -> Remote repository
Remote repository -> git fetch -> Remote-tracking references
```

## 2. Setup and repository creation

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
git init
git clone <repository-url>
```

Do not commit passwords, tokens, private SSH keys, API keys or sensitive company data.

## 3. Inspecting status and history

```bash
git status
git status --short
git branch
git branch --show-current
git branch -a
git branch -vv
git log
git log --oneline
git log --oneline -5
git log --oneline --graph --decorate --all
git show HEAD
git show --stat HEAD
```

Short status markers: `??` untracked; ` M` unstaged modification; `M ` staged modification; `A ` staged addition; `D ` staged deletion.

## 4. Stage, diff and commit

```bash
git add <file>
git add <directory>
git add -p
git diff
git diff --staged
git diff --cached
git commit -m "Describe the change"
git show --stat HEAD
```

`git diff` shows unstaged changes; `git diff --staged`/`--cached` shows staged changes. Prefer selective staging over `git add .` when unrelated files are present.

### .gitignore example

```gitignore
.venv/
venv/
.env
.env.*
__pycache__/
*.pyc
.vscode/
*.pem
*.key
```

`.gitignore` does not automatically untrack files already committed.

## 5. Branches

```bash
git branch
git branch <name>
git switch <name>
git switch -c <new-name>
git branch -m <new-name>
git branch -d <name>
```

Use feature branches for focused changes. `git branch -d` protects unmerged work; `-D` force-deletes and should not be used casually.

## 6. Remotes: origin, fetch, pull and push

```bash
git remote -v
git remote add origin <url>
git remote set-url origin <url>
git fetch origin
git pull --ff-only origin main
git push -u origin <branch>
git push origin main
```

- `origin` is the conventional name for the cloned remote.
- `origin/main` is a local remote-tracking reference, not the remote branch itself.
- `fetch` downloads objects and updates remote-tracking refs; it does not merge.
- `pull` fetches and then integrates.
- `push` publishes local commits.

Inspect before integrating:

```bash
git fetch origin
git status
git log --oneline --graph --decorate --all
git diff main..origin/main
git diff origin/main..main
```

Pull strategies:

```bash
git pull --no-rebase origin main
git pull --rebase origin main
git pull --ff-only origin main
```

Merge integrates histories; rebase replays local commits; fast-forward-only refuses if a fast-forward is impossible. Inspect divergence and choose deliberately.

## 7. Merge and merge conflicts

```bash
git switch main
git merge <feature-branch>
git merge --no-ff <feature-branch>
```

Conflict markers look like:

```text
| <<<<<<< HEAD
current-branch content
| =======
incoming-branch content
| >>>>>>> feature-branch
```

Resolve the file, remove markers, then:

```bash
git status
git diff
git add <resolved-file>
git commit
```

For an in-progress merge, `git merge --abort` attempts to return to the pre-merge state.

### Merge vs rebase

| Merge | Rebase |
|---|---|
| Joins histories; may create a merge commit | Replays commits onto a new base |
| Preserves branch topology | Produces a more linear history |
| Does not rewrite existing commits | Rewrites replayed commit IDs |
| Useful for shared integration | Useful for private feature-branch updates |

## 8. Rebase and conflict handling

```bash
git fetch origin
git switch feature/my-branch
git rebase origin/main
```

When a conflict occurs:

```bash
git status
git diff
# edit file and remove conflict markers
git add <resolved-file>
git rebase --continue
```

Other controls:

```bash
git rebase --abort
git rebase --skip
```

`--continue` proceeds; `--abort` cancels and restores the original state; `--skip` omits the current commit's patch. Use skip only when intentionally discarding that patch. Avoid rebasing shared branches: rewritten commits have new IDs. Do not force-push casually.

## 9. Reset, revert and reflog

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit-hash>
git reflog
git reflog --oneline
git branch recovery-branch <commit-hash>
```

- `reset --soft`: move HEAD; changes remain staged.
- `reset --mixed`: move HEAD; changes remain unstaged.
- `reset --hard`: also resets working tree; **can discard uncommitted changes**.
- `revert`: creates a new commit that reverses another commit; generally safer for shared history.
- `reflog`: records recent local movements of HEAD and refs; useful for locating commits.

## 10. Stash

```bash
git stash
git stash push -m "work in progress"
git stash -u
git stash list
git stash show -p stash@{0}
git stash apply
git stash pop
git stash drop stash@{0}
git stash clear
```

`apply` reapplies but keeps the stash; `pop` reapplies and removes it if successful. `-u` includes untracked files. `drop` and `clear` remove saved stash entries.

## 11. Cherry-pick

```bash
git switch <destination-branch>
git cherry-pick <commit-hash>
```

Cherry-pick applies one selected commit's change onto the current branch, creating a new commit. On conflict, resolve, stage and run `git cherry-pick --continue`; cancel with `git cherry-pick --abort`.

## 12. Detached HEAD and recovery

Detached HEAD means HEAD points directly to a commit rather than a branch.

```bash
git checkout <commit-hash>
# or
git switch --detach <commit-hash>
git status
```

A commit can be created while detached, but it is not automatically attached to a named branch. Preserve it before switching away:

```bash
git switch -c <recovery-branch>
```

If already switched away:

```bash
git reflog
git branch <recovery-branch> <commit-hash>
```

The commit is not instantly deleted when leaving detached HEAD, but can become difficult to locate and may eventually be garbage-collected if no reference points to it.

## 13. Amend

```bash
git commit --amend
git commit --amend -m "Updated message"
git commit --amend --no-edit
```

Amend replaces the latest commit; stage the additional changes first. The commit hash changes. Avoid amending commits already shared with others unless the team agrees to rewrite history.

## 14. Blame

```bash
git blame <file>
git blame -L 10,20 <file>
```

Shows the last commit and author associated with each line. It is an investigation aid, not proof of fault or intent.

## 15. Safe git clean

```bash
git clean -n
git clean -n -d
git clean -f
git clean -f -d
```

`-n` previews; `-d` includes untracked directories; `-f` performs deletion. **Always preview and inspect first.** A broad `git clean -fd` can delete untracked notes and labs.

## 16. Fork and upstream

In a fork workflow, `origin` points to your fork and `upstream` points to the original project.

```bash
git clone <your-fork-url>
git remote add upstream <original-repository-url>
git remote -v
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

Fetch downloads upstream references; merge integrates upstream changes locally; push updates your fork.

## 17. Pull Request workflow

1. Create a feature branch.
2. Make a focused change and commit it.
3. Push the feature branch.
4. Open a PR into the target branch.
5. Describe the change and review Files changed.
6. Address review feedback.
7. Merge the PR.
8. Verify the change on the target branch.
9. Delete the source branch when no longer needed.

A merged PR and its discussion remain on GitHub after its source branch is deleted.

## 18. Branch comparison and cleanup

```bash
git log --oneline main..HEAD
git log --oneline HEAD..main
git diff main...HEAD
git rev-list --left-right --count origin/main...main
git branch --merged main
git branch --no-merged main
git branch -vv
git fetch --prune origin
```

`main..HEAD` lists commits reachable from HEAD but not main. `git diff main...HEAD` compares the merge base with HEAD, useful for feature review. `--merged` and `--no-merged` help classify branches. `fetch --prune` removes stale remote-tracking refs, not local branches.

## 19. Safe daily workflow

```bash
git status
git switch main
git pull --ff-only origin main
git switch -c feature/short-description
# edit
git diff
git add <specific-file>
git diff --staged
git commit -m "Describe the change"
git push -u origin feature/short-description
```

Before merging: verify branch, status, commit list, diff, target branch and tests.

## 20. Troubleshooting

| Situation | First response |
|---|---|
| Wrong directory | `pwd`, then `cd <repo>` |
| Unsure what changed | `git status`, `git diff` |
| Staged wrong file | `git restore --staged <file>` |
| Inspect a commit | `git show <hash>` |
| Diverged branches | `git fetch`, inspect graph, choose merge/rebase |
| Merge conflict | resolve markers, `git add`, commit |
| Rebase conflict | resolve, `git add`, `git rebase --continue` or `--abort` |
| Find old commit | `git reflog` |
| Detached HEAD | create a branch at the commit |
| Remove untracked files | `git clean -n -d` first |
| Find line history | `git blame <file>` |

## 21. Interview revision questions

1. Git vs GitHub?
2. Working tree vs staging area vs repository?
3. `fetch` vs `pull`?
4. Local branch vs remote-tracking branch?
5. Merge vs rebase?
6. What causes a merge conflict?
7. Reset vs revert?
8. `--soft`, `--mixed`, `--hard`?
9. What is reflog?
10. What is detached HEAD and how do you preserve a commit?
11. What does amend do, and why can it be risky after push?
12. Stash `apply` vs `pop`?
13. What does cherry-pick do?
14. How do you use `git clean` safely?
15. What does blame show?
16. `origin` vs `upstream`?
17. What happens to a merged PR after branch deletion?
18. How do you inspect feature commits not yet in main?

**Scope:** This is the consolidated reference for the Git topics already covered. It does not add new syllabus topics.
