# Submodule maintenance

The central repository records Git links for `backend/` and `frontend/`. `.gitmodules` lists the public upstream URLs and the `main` branch for each component. A normal recursive clone checks out the recorded revisions. `git submodule update --remote` follows the upstream branch.

## Synchronization

`.github/workflows/sync-submodules.yml` is scheduled at minute 17 of every hour (UTC) and supports manual dispatch on the default branch. It checks out the current tip of that branch and fetches both upstream `main` branches. It commits the two Git links together whenever either changes. The commit message records the resulting short IDs. The workflow uses a single concurrency group and a normal fast-forward push. If a separate push moves the default branch while the workflow is running, Git can reject the push. Re-run the workflow or let the next scheduled run pick up the change.

GitHub runs scheduled workflows on the default branch and may delay runs under load. For manual dispatch, the workflow file must exist on the default branch and the operator needs repository write access. [GitHub Actions events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Manual dispatch](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

## Permissions and branch rules

The job requests `contents: write` for the central repository's `GITHUB_TOKEN`. The public component repositories can be fetched with read access. The job pushes only to the central repository. A push from `GITHUB_TOKEN` generally does not trigger another workflow listening for `push`. [GITHUB_TOKEN behavior](https://docs.github.com/en/actions/concepts/security/github_token)

The central repository must allow GitHub Actions, the pinned checkout action and direct pushes by its workflow identity. Required pull requests, status checks, signed commits or restricted push actors can prevent the sync commit from landing. If those rules apply, advance the Git links through the usual pull-request review and update the automation to match the policy. [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## Inspect or update the recorded revisions

```bash
git submodule status --recursive
git submodule update --init --remote -- backend frontend
git diff --submodule=log
```

Review both revisions before staging the Git links for a maintenance commit. To restore the revisions recorded in `HEAD` when the submodule working trees are clean, run `git submodule update --init --recursive`.
