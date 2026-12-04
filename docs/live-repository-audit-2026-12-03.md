# Live Repository Audit — 4 December 2026

Repository: [prayaggaikwad96/Computer-Classes](https://github.com/prayaggaikwad96/Computer-Classes)

This is a remote-only snapshot. It does not verify local worktree state, ignored/untracked files, independent backups, physical restore tests, or security settings that are not exposed through the connected GitHub integration.

## Executive status

- Repository is public, unarchived, and uses `main` as its default branch.
- Current `main`: `fc9bb23ba8f7bdf52a828afdae02e4dd0b3e14ec`.
- Current `Developer`: `5ca4473e12569f31041581170ae4e9f3d9ddd7d0`.
- Compare (`Developer` base, `main` head): `main` is **3 commits ahead and 0 behind**. The remote graph is fast-forward-compatible.
- Branch listing: **22 refs** at this snapshot — 2 primary refs and 20 other refs, including 1 safety backup reference. Preserve all non-primary refs until their purpose and unique history have been checked.
- Branch API reports `main protected=true` and `Developer protected=false`.
- The repository rulesets endpoint returned no rulesets. Detailed classic branch-protection settings could not be read through the connected integration (403).
- Current `main` head `fc9bb23ba8f7bdf52a828afdae02e4dd0b3e14ec` has **3/3 check-run records completed successfully** at capture. CodeQL is configured for GitHub Actions workflows only; this is not a general test suite for course materials.
- Dependabot is configured for weekly GitHub Actions dependency updates only.

## Pull requests

| PR | State | Base ← head | Scope / disposition |
| --- | --- | --- | --- |
| [#26](https://github.com/prayaggaikwad96/Computer-Classes/pull/26) | Open, draft | `Developer` ← `main` | 3 commits; 5 files; 142 additions and 19 deletions. Draft sync proposal; do not merge until local recovery, branch protection and final diff review pass. |
| [#27](https://github.com/prayaggaikwad96/Computer-Classes/pull/27) | Merged 4 December 2026 | `main` ← documentation branch | Three documentation/governance files; merged as `fc9bb23ba8f7bdf52a828afdae02e4dd0b3e14ec`. |

PR #27 published the refreshed README, branch protection policy, and live audit. PR #26 remains the only open pull request.

## Branch inventory and retention

The remote branch list contains 22 refs: `main`, `Developer`, 19 non-primary work/review/maintenance branches, and one `safety/backup-developer-2026-10-30` ref. Do not delete these branches just to reduce the branch count. Review each branch's unique commits, PR references, and purpose first; retain the safety reference until an independent external recovery copy has been verified.

## Branch protection and governance

- `main` reports `protected=true`.
- `Developer` reports `protected=false`.
- No repository rulesets were returned.
- Detailed classic branch-protection settings could not be read. The exact review count, required checks, bypass actors, administrator enforcement, force-push restrictions, and deletion restrictions remain unverified.

Keep `main` protected. Protect `Developer` before using it as a routine integration target. Use required checks only when they reliably run on every relevant pull request. Require resolved review conversations, block force pushes and deletion, and document any emergency bypass. Request independent review when available; do not treat owner-authored comments as independent approvals.

## PR #26 — main-to-Developer synchronization

PR #26 is a draft proposal with `main` as the head and `Developer` as the base. GitHub reports:

- Main: `fc9bb23ba8f7bdf52a828afdae02e4dd0b3e14ec`.
- Developer: `5ca4473e12569f31041581170ae4e9f3d9ddd7d0`.
- Main 3 commits ahead, Developer 0 commits ahead.
- Five changed paths: `.github/BRANCH_PROTECTION.md`, `.github/dependabot.yml`, `.github/workflows/codeql.yml`, `README.md`, and `docs/live-repository-audit-2026-12-03.md`.
- PR metadata: 142 additions and 19 deletions.

The current `main` head had 3/3 returned check-run records completed successfully at this audit snapshot. PR checks must still be verified on the exact PR head after any changes.

Do not merge until:
1. The complete five-file patch and all three commits are reviewed.
2. The local Computer-Classes worktree is checked for uncommitted, untracked, ignored, and local-only changes.
3. A private backup is created and restore-tested.
4. Exact-head checks pass.
5. Developer protection is configured and verified if the branch remains active.

No primary ref has been moved, no force push has been used, and no recovery branch has been deleted by this audit.

## Security and dependency coverage

- CodeQL workflow runs on pushes and pull requests for `main` and `Developer`, weekly, and by manual dispatch. Its configured language is `actions`; it scans GitHub Actions workflow code, not every course note or program in this archive.
- Dependabot checks the GitHub Actions ecosystem at the repository root weekly. It does not currently declare other package ecosystems.
- A successful CodeQL check is not proof that there are no Dependabot alerts, secret-scanning alerts, or vulnerabilities in every educational sample.
- The connected integration did not provide complete security-alert inventories. No zero-alert claim is made.

## Local recovery — outstanding

Remote GitHub access cannot verify the local Computer-Classes working copy, local-only commits, untracked or ignored files, external backup copies, or restore tests. Before synchronizing, inspect the local worktree, create a private backup, copy it to independent storage, verify hashes, and test restoration from that copy. Do not upload backups containing credentials or personal data.

## Historical audit

[The 21 November account remediation audit](github-account-remediation-audit-2026-11-21.md) is retained as historical evidence. It is not the current branch/protection snapshot.

This audit is a remote point-in-time view only. It does not claim that local devices are synchronized, that every branch is backed up, or that all security settings and alerts have been certified.
