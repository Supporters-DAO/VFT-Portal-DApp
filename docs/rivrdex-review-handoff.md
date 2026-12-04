# Audit handoff: Tokenator Curve Launch fixes

This branch, `audit-fix`, is the review branch for the fixes made to Tokenator Curve Launch v2
after the external audit of 2026-12-03. It is a copy of `audit-fixes-2026-12-03` from the
personal fork (`github.com/shashwatweb3/VFT-Portal-DApp`) at commit
`ae92717a65f76106bd338a61b964ffd49a05e658`, pushed unchanged so that the audit fixes,
documentation and original commit history stay intact. This document is the only addition.

## What is in it

- The audit fixes: each fix is its own commit referencing the finding ids. Contract fixes have a
  regression test unless the findings table says otherwise.
- The remediation record: [`docs/audit-2026-12-03-fixes.md`](audit-2026-12-03-fixes.md) lists
  every finding id, the auditor's recommendation, the resolution, the commits and the tests,
  plus the owners' decisions of 2026-12-04.
- The audit package: [`docs/audit/README.md`](audit/README.md) covers scope, toolchain and how
  to reproduce every claim.
- Messages ready for RivrDEX: [`docs/rivrdex-asks.md`](rivrdex-asks.md).

## Status

Fixes are complete and verified locally. Of the distinct findings, 96 are fixed, 11 accepted,
3 are owner actions outside this repository and 7 are not applicable; none is left needing a
decision. Nothing has been deployed: no transaction was sent to any public network, and no
website, infrastructure or contract was changed by this branch.

Current review status: **awaiting RivrDEX review.** Reviewers should start with
`docs/audit-2026-12-03-fixes.md`; the `docs/audit/README.md` reproduce steps give the test
commands for each package.
