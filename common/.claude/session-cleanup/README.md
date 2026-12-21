# Session cleanup

Scripts that free disk from Claude Code sessions. No skill runs them for cleanup. Hooks and the daily job run them.

| Script | Run by | What it does |
|---|---|---|
| `ledger_hook.py` | `PostToolUse` hook on `Bash` and `EnterWorktree` | Records each simulator, worktree, `-derivedDataPath` folder, and package clone that a session creates. |
| `archive_hook.py` | `SessionEnd` hook, and `PostToolUse` hook on `archive_session` | When a session is archived, runs `session-resources.py cleanup --final` for it. |
| `session-resources.py` | the archive hook and the daily job (`cleanup`), `/report` and `/rollup` (`report`) | Reports on or removes what a session owns. Prints JSON. |

The hooks are in `~/dotfiles/common/.claude/settings.json`.
The daily job is the scheduled task "Daily dev disk cleanup" (`worktree-cleanup-daily`).

## Ledger

The ledger is `~/.claude/session-ledgers/<session id>/ledger.jsonl`.
`session-resources.py cleanup` removes only items in the ledger. The one exception: it also removes items that nobody can own.
These are "unavailable" simulators and DerivedData whose project no longer exists.
The app's own worktrees are not in the ledger. The daily job handles them.

## session-resources.py actions

- `report`: read-only. Prints the git and PR state, `idle_days`, the ledger, and the actions that a cleanup would take. It does not look for orphan DerivedData. Add `--final` to see the actions of a final cleanup.
- `cleanup`: removes shut-down ledger simulators and clean, pushed ledger worktrees that nobody used for 7 days. Add `--dry-run` to change nothing.
  `--worktree-stale-days N` changes the 7 days. Last use is the newest of the app's session activity for the folder and the mtimes of the folder, git `HEAD`, `index` and the `HEAD` reflog.
  A worktree with an unknown last use is kept. A kept worktree stays in the ledger, so the daily job removes it once it is stale.
  The one-week limit covers worktrees only. DerivedData, simulators and package clones keep their own schedules.
- `cleanup --final`: the session ended. Also deletes its ledger DerivedData, its ledger package clones, and its booted simulators.
  A recorded DerivedData path is kept when it is home, the cwd, a repo, an ancestor of these, or holds a project.
  The cwd's default DerivedData is not deleted, because another session can share the cwd. The sweep deletes it later.
  A package clone is a direct child of `~/Library/Developer/Xcode/SourcePackages`.
  A recorded clone is kept when it is a symlink, holds no SwiftPM checkout marker, or a running `xcodebuild` uses it.
  This action never deletes a clone that no ledger holds. The sweep deletes those when they are stale.
- `cleanup --no-orphans`: skip DerivedData whose project is gone.
- `cleanup` holds a per-session lock. If the simulator list fails, the script changes nothing and exits 2.
- `cleanup --sweep [--dry-run]`: machine-wide. Deletes stale worktree DerivedData and old session-named simulators that no ledger owns. Only the daily job uses it.
  It also deletes package clones that nothing has used for 7 days (`--sp-stale-days`). It does not read the ledgers for this.
  It keeps a package folder with the name of a checkout in `~/Development` or `~`, because that folder is a shared base.
  It keeps a package folder that a running `xcodebuild` uses.
- `--session <id> --cwd <dir>`: act for a different session.
- A git query that fails gives `git.error` and a null field. Callers treat it as unverified, not clean.
- The JSON `pr` is null for no PR, and has `state: UNKNOWN` when the lookup failed. On a detached HEAD, the lookup finds the PR by the HEAD commit. `worktrees` has the git and PR state of each ledger worktree.
- The ledger hook records a worktree, a `-derivedDataPath` folder, or a package clone only when this Bash call created it, and skips commands with `||` or `if`.
- The ledger hook finds a package clone in `cp`, `ditto`, `rsync`, `mkdir`, and `xcodebuild -clonedSourcePackagesDirPath` commands.
  A clone that a ledger already holds keeps its first owner.
  The path must be literal, or start with `~` or `$HOME`. A path in a different shell variable is not recorded.

## Logs

- `~/.claude/session-ledgers/archive-hook.log`: one line for each archive hook call.
- `~/.claude/session-ledgers/<id>/archive-cleanup.json`: output of the final cleanup.
- `~/Development/worktree-cleanup.log`: daily job results.
