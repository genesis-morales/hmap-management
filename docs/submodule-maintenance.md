# Submodule maintenance

The central repository records exact Git commits for `backend/` and `frontend/`. A recursive clone checks out those revisions. Each entry in `.gitmodules` follows upstream `main` when a maintainer explicitly requests an update.

## Review updates

The `Review submodule updates` workflow runs on manual dispatch. It compares the revisions in the central default branch with both upstream `main` branches and reports the commit IDs in the run summary. It uses the central repository's read-only `GITHUB_TOKEN`. The submodules are public. Manual dispatch requires repository write access and the workflow file on the default branch. [Manual dispatch](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

1. Review the upstream changes and test results for the proposed commits. For the first update, confirm that both security changes are included and complete the [Render security checks](render-security-check.md).
2. On a separate central branch, update and inspect the references.

   ```bash
   git submodule update --init --remote -- backend frontend
   git diff --submodule=log
   ```

3. Open a pull request with the two commit IDs, upstream pull requests or release links, and verification results. Require review before updating `main`.

Keep the scheduled trigger disabled until the security checks are complete. If periodic checks are restored, use the schedule to report available revisions and keep changes to `main` behind pull-request review.

Run `git submodule update --init --recursive` to restore the recorded revisions when the two submodule working trees are clean.
