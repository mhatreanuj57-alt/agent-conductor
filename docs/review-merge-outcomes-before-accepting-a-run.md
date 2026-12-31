# Review merge outcomes before accepting a run

## Verify independent edits

In a throwaway repository let two stub workers update different files. Compare the final tree against the starting commit.

Both intended edits should appear once. Inspect any additional filenames before trusting the merge.

## Rehearse an overlapping edit

Have both stubs replace the same original line with different markers in an isolated test repository.

Check the conflict is visible in the result and no silent winner is presented as two successful edits.

## Review a no-change worker

Run a stub that exits successfully without touching the tree.

Compare the report to the actual diff. A successful exit alone supplies no patch.

## Inspect failed task residue

Have a disposable worker write a partial result and then return a failure code.

Check whether the partial file entered the final tree. Record its disposition against that task.

## Reconcile the final report

Map each reported change to a path in `git diff --name-status START..HEAD` after replacing START with the baseline SHA.

Check unexplained files and missing outputs before copying any result into a real project.
