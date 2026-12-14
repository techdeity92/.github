# Contributing

## Engineering principles

- Simplicity: choose the smallest solution that satisfies the requirements.
- Correctness: define expected behavior and verify it with evidence.
- Reproducibility: record the revision, toolchain, dependencies, inputs and commands needed to reproduce material results.
- Security: apply least privilege, protect sensitive information and address relevant vulnerabilities.
- Efficiency: automate deterministic work; use judgment where it adds value.
- Maintainability: follow repository conventions and established language-specific practices.

## Changes

Understand the problem, constraints and acceptance criteria before implementation. Prefer focused, reviewable changes. Preserve existing contracts unless a breaking change is explicitly intended and justified. Document consequential trade-offs; link a design decision when useful.

Use the repository's existing formatting, linting, testing and build commands. Add or update tests for changed behavior and regressions. Do not weaken checks or hide findings to make validation pass.

## Validation

Run the applicable repository-defined checks before requesting review. Record actual outcomes and link evidence for the exact candidate revision, distinguishing local results from CI and pull request heads from merge candidates. Include relevant environment, inputs, seeds and tolerances when needed for reproduction.

Report failures, skipped checks, unavailable tools and uncertainty. Revalidate affected behavior after changes to the candidate. Scale independent review and testing with risk; passing checks establish only what those checks cover.

Prefer pinned toolchains, dependencies and CI actions where practical. Verify security updates and use immutable identifiers and artifact digests when required by the project.

## Pull requests

Use a short, specific title and describe the purpose, changes, validation and impact. Include root cause, design trade-offs, migration, rollback or performance evidence only when relevant. Link detailed evidence instead of repeating it.

Write plainly and precisely. Avoid promotional claims, filler and development diaries. The same evidence and quality requirements apply to human and AI-assisted contributions. Verify generated code and claims; never include confidential prompts, credentials or private data.

Follow repository-specific instructions and authorization requirements. Neither a template nor a passing test grants permission to publish, merge or deploy.

## Reporting

Use the issue templates for bugs and feature requests. Report security concerns according to the [security policy](https://github.com/techdeity92/.github/blob/main/SECURITY.md), not in public issues.
