# Branch Protection Policy — 4 December 2026

Repository: [prayaggaikwad96/Computer-Classes](https://github.com/prayaggaikwad96/Computer-Classes)

## Verified live state

| Item | Observed value |
| --- | --- |
| Default branch | `main` |
| Current `main` SHA | `c638578012fd66fdab0e24fecc4451c2cbe2b33f` |
| Current `Developer` SHA | `5ca4473e12569f31041581170ae4e9f3d9ddd7d0` |
| `main` ahead / `Developer` behind | 4 / 0 commits |
| `main` branch protected flag | `true` |
| `Developer` branch protected flag | `false` |
| Repository rulesets | None returned |
| Open synchronization PR | [#26 — draft](https://github.com/prayaggaikwad96/Computer-Classes/pull/26); 4 commits, 5 changed files; 145 additions / 19 deletions |

The flags are GitHub's branch-listing observations. The detailed classic branch-protection endpoint returned an access error through the connected integration, so the exact review count, required contexts, bypass rules, administrator enforcement, force-push and deletion restrictions could not be independently verified. An empty rulesets response does not negate classic branch protection.

## Recommended policy

- Keep the default branch `main` protected.
- If `Developer` remains an active integration branch, protect it as well before treating it as a normal merge target.
- Require pull requests and resolved review conversations on both active branches.
- Require exact, stable checks that run for every applicable pull request. Do not require checks that are skipped by path or branch filters.
- Block force pushes and branch deletion; include administrators in the protections and restrict bypass to documented emergencies.
- Request an independent review when another qualified reviewer is available. Do not count the author's own review as approval or create a mandatory approval rule that a solo maintainer cannot satisfy.
- Review Dependabot changes before merging. The current configuration checks GitHub Actions dependencies weekly.
- CodeQL currently analyzes GitHub Actions workflows only. Do not describe it as scanning all course examples or every language in the archive.

## Synchronization status

GitHub compares `Developer` as the base and `main` as the head:

- `main` is 4 commits ahead.
- `Developer` is 0 commits ahead.
- The remote graph is fast-forward-compatible.
- The current five changed paths are `.github/BRANCH_PROTECTION.md`, `.github/dependabot.yml`, `.github/workflows/codeql.yml`, `README.md`, and `docs/live-repository-audit-2026-12-03.md`.

[PR #26](https://github.com/prayaggaikwad96/Computer-Classes/pull/26) proposes that update as a draft PR. Live metadata reports 4 commits, 5 changed files, 145 additions and 19 deletions. Keep it draft until the exact patch is reviewed, the local working copy is inspected, an independent backup is verified and restorable, and `Developer` protection is configured if the branch remains active. The remote ancestry does not prove local files are clean or backed up.

## Apply and verify

Use **Repository Settings → Rules → Rulesets** or **Settings → Branches** to configure protection. This file documents the observed state and recommended policy; it does not change GitHub settings.

After making a settings change, verify the live branch flags, effective protection summary, exact required check contexts, bypass actors, and a harmless test pull request. Re-fetch the settings before describing a policy as active.

PR #27 merged on 4 December 2026 as `fc9bb23ba8f7bdf52a828afdae02e4dd0b3e14ec`; it published the audit and governance documentation refresh. The current `main` head had 3/3 check-run records complete successfully at the captured snapshot. PR #26 remains draft and is not approved for synchronization.
