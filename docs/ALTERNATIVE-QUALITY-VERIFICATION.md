# Proposed SP3 extension — Alternative quality verification

Date: 2026-12-12. Status: proposal, not a normative amendment. Maintainer authorized a separate file; original protocol files remain unchanged.

## Source and scope
SP3 v4.5 English source blob f1a1b2dc4dfddec06c0c3db8a7470e5fe2e9c4e5, Step 10 (Run Tests), Step 10.6 (CI/CD Quality Gates), and Golden Rules. Step 10.6 requires production CI/CD and records exact commit, commands, coverage, Sonar status, scanner results, limitations and rollback readiness. Local pre-commit checks already appear in SP3. This proposal addresses unavailable hosted CI, not failed quality checks. Full protocol study remains incomplete.

## Verification hierarchy
1. Prefer automated CI on every commit, using hosted or self-hosted infrastructure.
2. If hosted CI is unavailable, use reproducible local automation: a clean checkout of the exact candidate commit, pinned dependencies, test/lint/security/coverage commands equivalent to the project gates, recorded exit codes and artifacts. Run again on the integrated commit. Local verification is not proof of continuous remote enforcement.
3. If no execution environment is available, static review may proceed, but execution-dependent acceptance criteria remain UNVERIFIED. Never report skipped tests as passing.

## Evidence and quality gates
Record commit SHA, UTC time, environment/tool versions, commands, exit codes, test counts, coverage, SonarQube/SonarCloud status, secret/dependency scan results, skipped tests, limitations, rollback evidence and reviewer. Use synthetic data and redact secrets. Map risk to unit, integration, E2E, negative authorization and migration/rollback tests as applicable. Preserve the project's required coverage threshold; do not lower it to compensate for unavailable CI. SP3 contains both a 100% functionality coverage goal and illustrative 80% CI threshold; resolve applicability explicitly with maintainer rather than silently choosing the lower number.

Statuses: PASS (executed and passed), FAIL (executed and failed), UNVERIFIED (not executed), NOT_APPLICABLE (documented justification). A failed or unverified required gate blocks verified completion and production release. Documentation-only work may be reviewed independently when no runtime behavior changes, with applicable checks recorded.

## Production and recovery
This proposal does not waive SP3's mandatory production CI/CD requirement. Restore automated enforcement or obtain a separately reviewed normative amendment before production release. Do not bypass branch protection or mandatory checks. Record infrastructure blocker, owner, recovery plan and review date. Re-run gates after restoration; investigate discrepancies. No paid service is inherently required.

## Multi-agent integration
Apply docs/AI-COORDINATION.md: keep exclusive ownership during verification, record evidence in registry and implementation log, and do not mark completed before required gates and integration. A blocked task retains ownership until authorized handover.

## Rollback
Withdraw this proposal or revert its documentation commit. No runtime or production data affected.
