# Organization-wide Renovate configuration

[The inherited configuration](org-inherited-config.json) pins GitHub Actions in `steps[].uses` to full commit SHAs and keeps them up to date through pull requests. Pilot repositories can use this configuration without adding a local `renovate.json`.

## Roll out to a pilot repository

1. In the GitHub organization that owns this `renovate-config` repository, open **Third-party Access → GitHub Apps → Mend Renovate → Configure** in the organization settings. Confirm the app can access both the configuration repository and the pilot repository. Pick a pilot with at least one action referenced by a tag, such as `actions/checkout@v4`. [GitHub App repository access](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps#modifying-repository-access)
2. With app access in place, merge a commit that changes `org-inherited-config.json` on this repository's default branch. Mend enables organization inheritance when it detects a commit to that file. A formatting-only change to the JSON is enough to give Mend a new change to detect while preserving the configuration values. [Mend inherited configuration](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/#inherited-config)
3. Set the pilot repository to **Interactive** in the [Mend Developer Portal](https://developer.mend.io/). After its next run, open **Recent jobs**, select the latest job, and look for `Inherited config` in the debug log. Confirm the configuration includes `onboarding: false` and `requireConfig: optional`.
4. Review the pinning PR. The `uses:` line should contain the action's full commit SHA and the original tag as a comment for a pin-only change. Check that CI passes before expanding to more repositories.

## Troubleshoot

- **A `Configure Renovate` PR adds `renovate.json`.** Check the pilot's latest job for `Inherited config`. If it is missing, confirm app access, then merge another commit that touches `org-inherited-config.json`. Once inheritance is verified, close any outstanding setup PR unmerged to keep configuration centralized.
- **The job loads the configuration but opens no pinning PR.** Check whether the log shows `dryRun: lookup` and switch the pilot to **Interactive** if it is in Silent mode. Check that the pilot's default branch contains a tag-based action reference under `steps[].uses`. [Mend modes and job logs](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/)
