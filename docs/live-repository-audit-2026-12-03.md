# Live Repository Audit — 4 December 2026

Repository: [prayaggaikwad96/Computer-Classes](https://github.com/prayaggaikwad96/Computer-Classes)

This is a remote-only point-in-time snapshot. It does not verify local worktree state, ignored/untracked files, independent backups, physical restore tests, or security settings that are not exposed through the connected GitHub integration.

## Executive status

- Repository is public, unarchived, and uses `main` as its default branch.
- Current `main`: `c638578012fd66fdab0e24fecc4451c2cbe2b33f`.
- Current `Developer`: `5ca4473e12569f31041581170ae4e9f3d9ddd7d0`.
- Compare (`Developer` base, `main` head): `main` is **4 commits ahead and 0 behind**. The remote graph is fast-forward-compatible, not proof of local synchronization.
- Branch listing: **23 refs** — 2 primary refs (`main`, `Developer`) and 21 other refs, including one named safety backup. Preserve non-primary refs pending unique-history and independent recovery review.
- Branch API reports `main protected=true` and `Developer protected=false`.
- The repository rulesets endpoint returned no rulesets. Detailed classic branch-protection settings could not be read through the connected integration (HTTP 403).
- The branch API returned no required-check contexts for `main`. The exact effective protection requirements are unverified.
- Current `main` head `c638578012fd66fdab0e24fecc4451c2cbe2b33f` has **3/3 returned check-run records completed successfully** at the current check query. The records are CodeQL-related; CodeQL is configured for GitHub Actions workflows only. This is not a comprehensive application or course-material test suite.
- Dependabot is configured for weekly GitHub Actions dependency updates only.

## Pull requests

| PR | State | Base ← head | Scope / disposition |
| --- | --- | --- | --- |
| [#26](https://github.com/prayaggaikwad96/Computer-Classes/pull/26) | Open, draft | `Developer` ← `main` | 4 commits; 5 files; 145 additions and 19 deletions. Draft sync proposal; no independent review recorded. |
| [#27](https://github.com/prayaggaikwad96/Computer-Classes/pull/27) | Merged 4 December 2026 | `main` ← documentation branch | Documentation/governance update. |
| [#28](https://github.com/prayaggaikwad96/Computer-Classes/pull/28) | Merged 4 December 2026 | `main` ← documentation branch | Documentation update. |

PR #26 is the only open pull request returned by the current search. Keep it draft until local recovery, Developer governance, review and final checks are complete.

## Branch inventory and retention

The current branch search returned 23 refs: `main`, `Developer`, 20 non-primary work/review/maintenance refs, and `safety/backup-developer-2026-10-30`. The non-primary inventory includes historical documentation, CI, maintenance, security, and synchronization branches.

Do not delete branches merely to reduce the branch count. Compare each branch's unique commits, PR references and purpose first. Retain the safety reference until an independent external recovery copy has been verified.

## Branch protection and governance

- `main` reports `protected=true`.
- `Developer` reports `protected=false`.
- No repository rulesets were returned.
- The main branch API response did not expose any required-check contexts.
- Detailed classic branch-protection settings could not be read (HTTP 403). The exact review count, required checks, bypass actors, administrator enforcement, force-push restrictions and deletion restrictions remain unverified.

Keep `main` protected. Protect `Developer` before using it as a routine integration target. Configure stable required checks that actually run for every relevant PR, require resolved conversations, block force pushes and deletion, include administrators where appropriate, and restrict bypass to documented emergencies. Request independent review when available; do not count owner-authored comments as independent approvals.

## PR #26 — main-to-Developer synchronization

PR #26 is a draft proposal with `main` as the head and `Developer` as the base. Current GitHub metadata reports:

- Main: `c638578012fd66fdab0e24fecc4451c2cbe2b33f`.
- Developer: `5ca4473e12569f31041581170ae4e9f3d9ddd7d0`.
- Main 4 commits ahead, Developer 0 commits ahead.
- Five changed paths: `.github/BRANCH_PROTECTION.md`, `.github/dependabot.yml`, `.github/workflows/codeql.yml`, `README.md`, and `docs/live-repository-audit-2026-12-03.md`.
- PR metadata: 4 commits, 5 files, 145 additions and 19 deletions.
- No independent review submissions were returned.
- Three check-run records on the exact head completed successfully, all CodeQL-related. This is not the full test matrix for repository content.

Do not merge until:
1. The complete five-file patch and all four commits are reviewed.
2. The local Computer-Classes worktree is checked for uncommitted, untracked, ignored, nested and local-only changes.
3. A private backup is copied to independent storage, hash-verified and restore-tested.
4. Exact-head required checks are configured and pass; do not treat CodeQL-only checks as a complete test suite.
5. Developer protection is configured and verified if the branch remains active.
6. The README and audit snapshot remain current immediately before merge.

No primary ref has been moved, no force push has been used, and no recovery branch has been deleted by this audit.

## Security and dependency coverage

- CodeQL workflow runs on pushes and pull requests for `main` and `Developer`, weekly, and by manual dispatch. Its configured language is `actions`; it scans GitHub Actions workflow code, not every course note or program in this archive.
- Dependabot checks the GitHub Actions ecosystem at the repository root weekly. It does not currently declare other package ecosystems.
- Passing CodeQL does not prove that there are no Dependabot alerts, secret-scanning alerts, or vulnerabilities in every educational sample.
- The connected integration did not provide complete security-alert inventories. No zero-alert claim is made.

## Local recovery — outstanding

Remote GitHub access cannot verify the local Computer-Classes working copy, local-only commits, untracked or ignored files, external backup copies, or restore tests.

Before synchronizing, inspect the local worktree, create a private backup, copy it to independent storage, verify hashes, and test restoration from that copy. Do not upload backups containing credentials or personal data.

## Historical audit

[The 21 November account remediation audit](github-account-remediation-audit-2026-11-21.md) is retained as historical evidence. It is not the current branch/protection snapshot.

This audit is a remote point-in-time view only. It does not claim that local devices are synchronized, that every branch is backed up, or that all security settings and alerts have been certified.
