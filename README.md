# Organization-wide Renovate configuration

[The inherited configuration](org-inherited-config.json) pauses automatic onboarding while repositories with their own Renovate config continue using their existing dependency managers.

## Verify existing dependency updates

1. In the GitHub organization settings, open **Third-party Access → GitHub Apps → Mend Renovate → Configure**. Confirm the app can access this `renovate-config` repository and the repository you are checking. [GitHub App repository access](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps#modifying-repository-access)
2. After a change to `org-inherited-config.json` reaches the default branch, open the repository's **Recent jobs** in the [Mend Developer Portal](https://developer.mend.io/). In the job's debug log, find `Inherited config` and check that dependency extraction includes the managers the repository already uses. [Mend inherited configuration](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/#inherited-config)
3. After the next Interactive run, check whether Renovate has proposed replacements for any autoclosed PRs that are still needed. Replacement PRs may use different versions or groupings. [Renovate pull request behavior](https://docs.renovatebot.com/key-concepts/pull-requests/)

## Run a GitHub Actions pilot

1. Choose a repository with at least one action referenced by a tag in `steps[].uses`, such as `actions/checkout@v4`.
2. Scope the pilot rule to that repository. Set `pinDigests: true` for `matchManagers: ["github-actions"]` and `matchDepTypes: ["action"]`. If the rule is defined centrally, use `matchRepositories` to identify the pilot. Keep each repository's existing manager selection. [GitHub Actions pinning and updates](https://docs.renovatebot.com/modules/manager/github-actions/#digest-pinning-and-updating) · [Repository matching](https://docs.renovatebot.com/configuration-options/#packagerulesmatchrepositories)
3. Check the job log for the existing managers before running the pilot in **Interactive** mode. Review the pinning PR and check that CI passes. [Mend modes and job logs](https://docs.renovatebot.com/mend-hosted/hosted-apps-config/)
