# Submodule maintenance

The central repository records exact Git commits for `backend/` and `frontend/`. A recursive clone checks out those revisions. Each entry in `.gitmodules` follows upstream `main` when a maintainer explicitly requests an update.

## Existing clones

Point an existing clone at the canonical integration repository URL.

```bash
git remote set-url origin https://github.com/genesis-morales/hmap-management.git
git pull
git submodule update --init --recursive
```

## Review updates

The `Review submodule updates` workflow runs on manual dispatch. It compares the revisions in the central default branch with both upstream `main` branches and reports the commit IDs in the run summary. It uses the central repository's read-only `GITHUB_TOKEN`. The submodules are public. Manual dispatch requires repository write access and the workflow file on the default branch. [Manual dispatch](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

1. Review the upstream changes and test results for the proposed commits. For backend changes with operational impact, review the [Render security checks](render-security-check.md).
2. On a separate central branch, update and inspect the references.

   ```bash
   git submodule update --init --remote -- backend frontend
   git diff --submodule=log
   ```

3. Open a pull request with the two commit IDs, upstream pull requests or release links, and verification results. Require review before updating `main`.

The workflow is manual and read-only. Keep submodule updates on review branches and merge approved references through a pull request.

Run `git submodule update --init --recursive` to restore the recorded revisions when the two submodule working trees are clean.
