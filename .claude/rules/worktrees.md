# Worktrees go in ~/wt

Create every git worktree under `~/wt/`, named `<repo>-<branch-or-task>`:

    git -C ~/<repo> worktree add ~/wt/<repo>-<task> -b <branch>

VS Code doesn't index or watch `~/wt`, so worktrees there don't use Pylance or
file-watcher memory. Don't put worktrees in the home folder itself, inside the repo
(`.worktrees/`) or in `/tmp`. Prefer this over the EnterWorktree tool, which puts them in
`<repo>/.claude/worktrees/`. When the work is merged, remove the worktree:
`git -C ~/<repo> worktree remove ~/wt/<repo>-<task>`.

# Bulk data goes in ~/unindexed

Put eval runs, repo copies, datasets and other generated bulk under `~/unindexed/<project>/`,
not in the home folder or a repo. VS Code doesn't index or watch it either.
