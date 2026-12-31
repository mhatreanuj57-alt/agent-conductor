# Rehearse agent isolation with disposable worktrees

## Create a local baseline

Use a temporary repository with one committed text file and no remote. Record the starting commit and working tree status.

Use this revision to distinguish generated edits from preexisting files after the run.

## Separate task ownership

Give two stub workers different output filenames and distinct content markers.

Review the plan for overlapping paths before running either worker. Each result should be attributable to one task.

## Compare worktree roots

During a local rehearsal inspect `git worktree list --porcelain`.

Each active worker should have a distinct directory. Compare paths with the assigned branches.

## Check untracked output capture

Have one stub worker create an expected report without staging it.

After collection compare the report contents against the worker marker and check for unrelated temporary files.

## Exercise a timeout

Use a sleeping stub with a short local timeout and an independent worker that exits promptly.

Check the report distinguishes timeout from success and records whether the other output survived.
