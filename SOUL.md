# FastLED Soul

How agents work across the FastLED repositories. Each repository's own `AGENTS.md` or `CLAUDE.md` holds the detailed rules and wins if the two disagree.

## Clean Up Merged Worktrees

A worktree is finished when its pull request merges. Remove it in the same session, without waiting to be asked. Also remove finished worktrees that other sessions left behind. Each one costs gigabytes of disk and is one more checkout to upgrade when a pinned tool changes.

Before you remove a worktree, check all of these:

1. **Merged:** its pull request is merged, not just closed.
2. **Nothing unpublished:** its last commit is part of that pull request or the default branch. Check submodules too.
3. **Nothing uncommitted:** `git status --porcelain` prints nothing.
4. **Nothing worth keeping is ignored:** `git status --porcelain --ignored` lists only build output, caches and virtual environments.
5. **Not in use:** it is not locked, and no process or session is working in it.

Then run `git worktree remove <path>` and delete the local branch. Git refuses to remove a worktree that contains submodules; use `--force` only for that reason, and only after all five checks pass.

If any check fails, leave the worktree alone and report what you found. Never delete work that exists nowhere else.
