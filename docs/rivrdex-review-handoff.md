# Audit handoff: final Tokenator Curve Launch fixes

This branch, `audit-fix-final`, is the handoff branch for the final round of fixes to Tokenator
Curve Launch v2 after the external audit of 2026-12-03. It is a copy of
`audit-fixes-2026-12-04-review` from the personal fork
(`github.com/shashwatweb3/VFT-Portal-DApp`) at commit
`5f0d2d62b0ebbb94caa2a37c8d43fe46b743f77c`, pushed unchanged so that the implementation, audit
fixes, documentation, tests, commit history and original authorship stay intact. This document
is the only addition.

## What is in it

- The audit fixes and the review fixes: each fix is its own commit referencing its finding or
  review id. Contract fixes have a regression test unless the findings table says otherwise.
- The remediation record: [`docs/audit-2026-12-03-fixes.md`](audit-2026-12-03-fixes.md) lists
  every audit finding id, the resolution, the commits and the tests, the owners' decisions of
  2026-12-04, and in section 8 the internal review of 2026-12-04 (R-01 to R-17).
- The audit package: [`docs/audit/README.md`](audit/README.md) covers scope, toolchain and how
  to reproduce every claim.
- Messages ready for RivrDEX: [`docs/rivrdex-asks.md`](rivrdex-asks.md).

## Status

This branch is ready for review, not signed off. No audit has passed and no external sign-off
has been issued. Review status: **awaiting RivrDEX review.**

- Audit findings of 2026-12-03: of the distinct findings, 96 fixed, 11 accepted, 3 owner
  actions outside this repository, 7 not applicable.
- Internal review of 2026-12-04 (section 8): of 17 review findings, 14 fixed, 2 hardened though
  not reachable (R-01, R-06), and 1 open owner decision (R-03). Two open residuals are
  documented in their rows (R-07, R-15).
- The fifth re-review of the keeper nonce handling (R-07) found nothing further.
- Nothing has been deployed: no transaction was sent to any public network, and this branch
  changes no website, infrastructure or contract.

Reviewers should start with `docs/audit-2026-12-03-fixes.md`; the `docs/audit/README.md`
reproduce steps give the test commands for each package.
