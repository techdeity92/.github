# Engineering Standards

Shared engineering standards and repository defaults.

Prefer simple, correct, secure and reproducible solutions. Scale verification with risk and use resources efficiently.

## Standards

- [Contribution guidelines](CONTRIBUTING.md)
- [Pull request template](PULL_REQUEST_TEMPLATE.md)
- [Security policy](SECURITY.md)
- [Bug report](.github/ISSUE_TEMPLATE/bug_report.yml)
- [Feature request](.github/ISSUE_TEMPLATE/feature_request.yml)

## Scope

GitHub displays supported defaults in repositories owned by this account when no corresponding local file exists. Local issue templates or their configuration override the entire shared issue-template directory.

Inherited files are not part of downstream clones or Git history. For reproducible local development and agent instructions, each project should keep its applicable commands, constraints and acceptance criteria in versioned local documentation (such as `AGENTS.md` for supported agents). Reference an approved revision of shared guidance when needed; do not rely on live remote instructions or assume automatic inheritance outside GitHub.

These defaults do not configure CI, enforce branch protection, grant permissions or license any project. Project-specific requirements govern implementation. Record justified deviations in the affected repository.

Review changes to these defaults for downstream impact before publication.

[GitHub default community files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
