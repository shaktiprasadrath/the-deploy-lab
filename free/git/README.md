# 8 Git mistakes and the command that fixes each one: the full list

From the reel "8 Git mistakes and the command that fixes each one". Free. Commands checked against the official Git documentation (https://git-scm.com/docs) on 27 Dec 2026. File and branch names are examples.

| # | The mistake | The fix | Careful |
|---|---|---|---|
| 1 | Typo in the last commit message | `git commit --amend -m "Fix login"` | Only before you push: it replaces the commit |
| 2 | Forgot a file in the last commit | `git add style.css` then `git commit --amend --no-edit` | Only before you push |
| 3 | Staged a file you did not mean to, such as `.env` | `git restore --staged .env` | The file stays on your disk. Add it to `.gitignore` next |
| 4 | Broke a file and want the clean version | `git restore app.js` | Your unstaged edits to that file are gone for good |
| 5 | Committed too early | `git reset --soft HEAD~1` | The commit goes, your work stays staged. Only before you push |
| 6 | A merge full of conflicts | `git merge --abort` | Commit or stash your own changes before any merge, or they may not come back |
| 7 | Pushed a bug | `git revert HEAD` | Adds a new commit that undoes the last one, so nobody's history breaks |
| 8 | Lost commits after a reset or a deleted branch | `git reflog`, then `git branch rescue 'HEAD@{1}'` | Pick the number from your own reflog; `1` is an example |

## Good to know

1. Already pushed? Use `git revert`, not `--amend` or `reset`. Those two rewrite history that other people may have.
2. If a secret was committed and pushed, removing the file is not enough. Change the secret first.
3. The reflog lives only on your machine and old entries expire, so rescue lost commits soon.
4. `HEAD~1` means "one commit before the current one". `HEAD@{1}` means "where HEAD was one move ago".

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube.
