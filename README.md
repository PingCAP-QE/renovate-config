# Organization-wide Renovate configuration

This repository defines shared dependency update rules. The Mend Developer Portal controls which repositories can run without their own Renovate config. Repositories outside the Actions pilot continue to use their existing dependency managers.

## Set the organization defaults

1. In the organization settings on GitHub, open **Third-party Access → GitHub Apps → Mend Renovate → Configure**. Verify that the app can access this `renovate-config` repository and each repository selected for the pilot. [GitHub App repository access](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps#modifying-repository-access)
2. Before merging a change that moves onboarding settings out of the inherited file, set the Mend organization defaults to **Require config file** on and **Create onboarding PRs** off. These defaults keep existing configured repositories eligible and prevent unselected repositories from joining without a config file. Keep the current Renovate mode for existing repositories. [Mend organization and repository settings](https://docs.renovatebot.com/mend-hosted/overview/) · [Renovate onboarding rules](https://docs.renovatebot.com/self-hosted-configuration/#requireconfig)
3. Merge the change to [`org-inherited-config.json`](org-inherited-config.json) on this repository's default branch. Mend detects commits to this file to enable organization inheritance. [Mend inherited configuration](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/#inherited-config)

## Enroll a repository in the Actions pilot

1. Choose a repository with GitHub Actions that have a version tag or a SHA with a version comment. Add its full GitHub repository name to each pilot rule's `matchRepositories` list in [`org-inherited-config.json`](org-inherited-config.json). The pilot updates Action references with full commit SHAs and leaves review and merge to maintainers. [Repository matching](https://docs.renovatebot.com/configuration-options/#packagerulesmatchrepositories) · [Action SHA updates](https://docs.renovatebot.com/modules/manager/github-actions/#digest-pinning-and-updating)
2. In the pilot repository's Mend **Dependencies** settings, turn **Require config file** off and keep **Create onboarding PRs** off. Run once in **Silent** mode, then open **Recent jobs** and look for `Inherited config` in the latest job's debug log. Confirm the proposed updates are limited to Action references.
3. Check the latest job for an existing repository outside the pilot. Verify that its usual dependency managers still detect updates. Switch only the confirmed pilot to **Interactive**, then review its first Actions update PR and CI result. [Mend modes and job logs](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/)
