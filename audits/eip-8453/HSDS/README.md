# HSDS Protocol

**Status:** Draft control specification  
**Audit subject:** EIP-8453 proposal documentation, references, and audit deliverables  
**Purpose:** Define measurable quality, completeness, reproducibility, and documentation standards.

## Quality dimensions

### A. Document integrity
- Markdown parses without unintended rendering defects.
- Headings, anchors, tables, code blocks, and metadata are internally consistent.
- Relative links to other EIPs follow the repository's contribution rules.
- Consensus-specification links use immutable commit-pinned URLs where required.
- Every external reference resolves and identifies the intended resource.

### B. Technical completeness
For a consensus-layer proposal, verify that the proposal explains, or explicitly marks as unresolved:
- Motivation, scope, terminology, and compatibility assumptions.
- State-transition and fork-transition behavior.
- Message formats, serialization, domains, and validation rules.
- Timing, committee/participant selection, weighting, and finality assumptions.
- Incentives, rewards, penalties, inactivity behavior, and failure modes.
- Security considerations, threat model, and liveness/safety trade-offs.
- Test vectors, reference tests, and client interoperability expectations.

A checklist item marked TBD, omitted, or unsupported is an open finding, not an implicit pass.

### C. Reproducibility
- Record exact tool versions, commands, environment, source commit, and output.
- Distinguish planned tests from executed tests.
- Preserve complete logs and exit codes.
- A passing local check does not substitute for the required upstream CI run.

### D. Reviewability
- Keep remediation minimal and isolated.
- Explain why the proposed change addresses the observed failure.
- Avoid unrelated semantic changes.
- Include a reviewer checklist and evidence pointers.

## Severity model

- **Critical:** Credible safety, integrity, or authorization failure; stop all progression.
- **High:** Material protocol ambiguity, unverified consensus behavior, or invalid required evidence; block acceptance.
- **Medium:** Significant completeness, reproducibility, or maintainability gap; remediation required before final acceptance unless independently justified.
- **Low:** Editorial or non-blocking quality issue; track to closure.

## Acceptance criteria

- No unresolved critical or high findings.
- Required proposal elements are present or explicitly tracked as open with no false completeness claim.
- Link policy is satisfied with verified immutable references.
- Validation is reproducible and independently witnessed.
- Evidence supports each claimed result.

**Current result:** Quality criteria defined. EIP-8453 technical completeness and regression validation remain unassessed by this new package. HSDS status: **NOT YET ACCEPTED**.
