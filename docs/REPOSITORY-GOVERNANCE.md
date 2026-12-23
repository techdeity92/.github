# Repository governance and onboarding

This public profile repository provides default community-health files to repositories
owned by `techdeity92`. GitHub displays the default PR template, issue templates,
contribution guidance and security policy when a repository does not override them.

## Enforceable versus advisory

- The shared PR template is **advisory/default text**, not a requirement enforced by GitHub.
- `.github/workflows/pr-description-standard.yml` is a reusable, read-only PR
  description **check**. It validates that the four prescribed sections exist in
  order and are substantive enough to avoid trivial placeholders. It cannot verify
  the truth or quality of technical evidence.
- Each project needs its own caller workflow committed to its default branch.
  A call from a project PR uses the central workflow at an immutable, reviewed
  commit SHA. The central workflow must be available at that SHA.
- A failed check blocks merges only if an available branch rule makes it
  mandatory. On account/plan combinations where protected branches and rulesets
  are unavailable, the owner must review a green check manually, and direct
  pushes and unreviewed merges are still technically possible.
- Personal-account `.github` defaults **do not automatically install workflows,
  rulesets, branch protection or settings in existing or future projects**.
  Do not claim enforcement is global without verifying the downstream controls.

## New repository checklist

1. Keep required project-specific rules, licenses and supported commands in the
   project repository, not solely in inherited account defaults.
2. Check template and issue-form inheritance; keep local overrides only when needed.
3. Add a minimal `.github/workflows/pr-description.yml` caller:
   ```yaml
   name: PR description
   on:
     pull_request:
       types: [opened, edited, synchronize, reopened, ready_for_review]
   permissions:
     contents: read
   jobs:
     required-description:
       uses: techdeity92/.github/.github/workflows/pr-description-standard.yml@<REVIEWED_FULL_COMMIT_SHA>
   ```
   Replace the placeholder with a reviewed, reachable immutable commit SHA.
4. Open a draft test PR with all four sections, verify the check passes,
   then edit a nonrelease test PR to omit a required section and verify it fails;
   restore the compliant text and confirm recovery.
5. When GitHub supports branch protection for the project, require PR review,
   restrict force pushes/deletion, and make the PR description check and
   relevant build/test checks required. Otherwise document and follow the
   manual gate and avoid direct pushes.
6. Assess project-specific CI, dependency scanning, secret handling,
   security reporting, release provenance and backups. Do not enable broad
   permissions or quota-consuming jobs by default.
7. Audit the standards periodically and when creating a new repository.

## Rollout

Review and merge the profile workflow before deploying project callers.
After merge, resolve the exact permanent central workflow commit SHA and
update caller PRs to that immutable SHA before merging them. Test on the
target repository. This profile alone cannot make any project check mandatory.
