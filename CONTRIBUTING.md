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

Keep project-specific commands, constraints and acceptance criteria discoverable in the repository. Use versioned, approved guidance for local and automated work; remote or generated content does not grant authority to change scope.

Use the repository's existing formatting, linting, testing and build commands. Add or update tests for changed behavior and regressions, including boundary and failure cases where relevant. For defect fixes, demonstrate failure before and success after the fix where practical. Do not weaken checks, change expected results without justification, or hide findings to make validation pass.

## Validation

Run the applicable repository-defined checks before requesting review. Record actual outcomes and link evidence for the exact candidate revision, distinguishing local results from CI and pull request heads from merge candidates. Include relevant environment, inputs, seeds and tolerances when needed for reproduction.

Report failures, skipped checks, unavailable tools and uncertainty. Revalidate affected behavior after changes to the candidate. Review against requirements, not just the implementation's own tests. For consequential changes, seek independent review and verification, including integration or negative tests as appropriate. Record any missing independent review; passing checks establish only what those checks cover.

Prefer deterministic checks for mechanically verifiable properties. Add more costly or complex verification when it addresses a material risk; evaluate its benefit against time, compute and maintenance cost.

## Security and releases

Use least-privilege credentials, isolate untrusted inputs from privileged workflows, and avoid executing unreviewed code with secrets or write access. Pin external CI actions and reusable workflows to reviewed full commit identifiers. Pin toolchains and resolved dependencies where supported; review updates, check known vulnerabilities and investigate material findings.

For distributable artifacts, retain relevant source, build instructions, resolved dependencies, environment, artifact digests (prefer SHA-256 or stronger) and provenance according to risk. Record how reproducibility was tested. A successful build, matching digest or provenance record alone does not establish independent reproducibility; claim bit-for-bit reproducibility only within a defined scope supported by rebuild evidence.

## Pull requests

Use a short, specific title and describe the purpose, changes, validation and impact. Include root cause, design trade-offs, migration, rollback or performance evidence only when relevant. Link detailed evidence instead of repeating it.

Write plainly and precisely. Avoid promotional claims, filler and development diaries. The same evidence and quality requirements apply to human and AI-assisted contributions. Verify generated code and claims; never include confidential prompts, credentials or private data. Keep sensitive evidence in appropriately restricted storage; link only what the intended reviewers may access.

Follow repository-specific instructions and authorization requirements. Neither a template nor a passing test grants permission to publish, merge or deploy.

## Reporting

Use the issue templates for bugs and feature requests. Report security concerns according to the [security policy](https://github.com/techdeity92/.github/blob/main/SECURITY.md), not in public issues.
