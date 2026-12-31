# IVPA Protocol

**Independent Verification & Production Authorization**

**Status:** Draft control specification  
**Purpose:** Separate implementation, independent verification, acceptance, and production authorization into distinct decisions.

## Separation of duties

- **Author/implementer:** Proposes and documents the change.
- **Technical reviewer:** Reviews scope, correctness, and diff; must not be the sole implementer.
- **Independent verifier:** Reproduces required tests and inspects evidence independently.
- **Risk/assurance approver:** Accepts residual risk within documented authority.
- **Production authority:** Makes a separate explicit decision for a named environment and release. This authority cannot be inferred from a GitHub merge, green CI, or audit completion.

Where the project cannot provide independent personnel, the limitation must be disclosed and production authorization withheld.

## Verification requirements

1. Verify repository, branch, base/head commit, and complete diff.
2. Verify immutable dependency/specification references and provenance.
3. Reproduce all required static, schema, documentation, and regression checks.
4. For consensus protocol changes, require protocol-level tests, test vectors, interoperability evidence, and client-team review appropriate to the change.
5. Review safety and liveness assumptions, failure handling, upgrade/fork compatibility, and rollback/containment.
6. Verify no secrets, credentials, private keys, personal data, or unrelated files were introduced.
7. Record tool versions, exact commands, timestamps, raw logs, exit codes, and artifact hashes.
8. Confirm all Critical and High findings are closed; Medium findings require closure or a documented, authorized exception with compensating controls.
9. Obtain an independent written acceptance with scope, limitations, reviewer identity, and date.
10. Obtain a separate production decision identifying release, environment, operator, monitoring, rollback, and explicit approver.

## Decision states

- **PENDING:** Evidence not yet complete.
- **REJECTED:** One or more mandatory criteria failed.
- **CONDITIONALLY ACCEPTED:** Only explicitly documented non-blocking conditions remain; no production permission unless the production authority separately approves.
- **ACCEPTED FOR REVIEW:** Evidence supports technical review only.
- **AUTHORIZED FOR PRODUCTION:** All required gates passed and the authorized production decision is recorded.
- **WITHHELD:** Missing, contradictory, or insufficient evidence.

## Hard prohibitions

- No automatic promotion from audit pass to production.
- No self-certification by the implementer.
- No mainnet transaction, validator activation, staking, key operation, or consensus-client release under this audit authorization.
- No use of fabricated test outputs, hashes, signatures, reviewer identities, or approvals.
- No waiver of unresolved safety-critical or high-severity findings through a documentation-only review.

## Current disposition

**WITHHELD.** This package authorizes creation and review of audit artifacts only. It does not authorize implementation of Ethereum consensus behavior or any production deployment.
