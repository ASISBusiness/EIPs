# ZDAVINCIE Protocol

**Status:** Draft control specification  
**Audit subject:** EIP-8453 evidence, governance, documentation controls, and proposed remediation  
**Purpose:** Provide an independent, evidence-led audit trail and assurance opinion.

## Audit principles

1. **Evidence before conclusion:** Every factual assertion must map to a source artifact, line/range, commit, log, or reproducible observation.
2. **Provenance:** Record source URL, repository identity, retrieval time (UTC), ref/commit SHA, artifact identifier, collector, and SHA-256 where bytes are available.
3. **Evidence classification:** Label each item as OBSERVED, VERIFIED, INFERRED, PROPOSED, or NOT TESTED. Do not promote an inference into a verified fact.
4. **Independence:** Reviewer must not be the sole author of the change under review.
5. **Completeness:** Record scope limitations, missing data, failed retrievals, stale evidence, and contradictory evidence.
6. **Risk-based review:** Assess safety, liveness, consensus correctness, cryptographic assumptions, governance, dependency integrity, and operational impact where applicable.
7. **Findings discipline:** Each finding has an ID, condition, criteria, cause (if known), consequence/risk, evidence, severity, owner, remediation, and closure test.
8. **Assurance limitation:** Documentation CI only establishes the checks actually run. It does not establish protocol correctness, client compatibility, economic safety, or production readiness.

## Required audit artifacts

- Evidence register with immutable identifiers and hashes
- Repository and commit provenance record
- CI run/job/log references and exit status
- Policy-to-failure mapping
- Findings register
- Risk and limitation statement
- Independent reviewer conclusion
- Closure evidence for each finding

## Finding record template

| Field | Required content |
|---|---|
| ID | Stable unique identifier |
| Condition | What was observed |
| Criteria | Applicable rule or control |
| Evidence | Exact source and immutable identifier |
| Classification | OBSERVED / VERIFIED / INFERRED / PROPOSED / NOT TESTED |
| Severity | Critical / High / Medium / Low |
| Risk | Consequence if unresolved |
| Remediation | Minimal proposed action |
| Closure test | Reproducible evidence required |
| Reviewer | Independent reviewer identity and date |

## Initial inherited finding

**ID:** EIP8453-LINK-001  
**Condition:** Prior audit identified a branch-based consensus-specs URL in the EIP-8453 proposal and an EIP validator failure associated with the markdown relative-link/commit-pinning policy.  
**Classification:** Prior audit observation; revalidation required before closure.  
**Severity:** Medium for the documentation validation defect. This classification does not rate the underlying consensus design.  
**Blocker:** The prior lookup of the named branch returned 404; the correct immutable target commit is not verified.  
**Closure:** Identify the authoritative intended specification revision, verify its full 40-character commit SHA and target path, update only in an authorized isolated proposal, and pass the applicable validator.

## Independence statement

This protocol defines an assurance process; it is not itself an independent audit opinion. No independent reviewer has signed or accepted this package.

**Current result:** Audit framework defined. ZDAVINCIE status: **NOT YET ACCEPTED**.
