# EIP-8453 Four-Protocol Audit Report

**Audit date:** 2026-12-30  
**Subject:** Ethereum EIP-8453, Decoupled Consensus  
**Audit workspace:** `ASISBusiness/EIPs`, branch `audit/eip-8453-four-protocols`  
**Upstream proposal:** `ethereum/EIPs#12566`  
**Overall decision:** **NOT ACCEPTED; PRODUCTION AUTHORIZATION WITHHELD**

## Executive result

The four protocol audit documents were reviewed separately and audit result records were created. Repository isolation and the structural integrity of the audit documents were partially verified. The underlying EIP-8453 proposal is not technically complete: the consensus-specification reference is mutable and currently resolves to a branch that GitHub reports as missing; test cases remain TBD; significant protocol integration and safety/liveness analysis remain TBD.

No upstream Ethereum repository was modified. No consensus implementation, client, validator, staking, wallet, key, transaction, or mainnet action was performed.

## Protocol results

| Protocol | Result | Main conclusion |
|---|---|---|
| GAHSE | PARTIAL PASS | Repository scope and isolation verified; CI and independent review remain open |
| HSDS | NOT ACCEPTED | Audit-document structure checked; EIP-8453 technical completeness fails |
| ZDAVINCIE | PARTIAL / NOT CERTIFIED | Root cause and policy supported; evidence provenance and independent sign-off incomplete |
| IVPA | WITHHELD | No independent acceptance; mandatory technical and CI evidence outstanding |

Detailed reports:
- [GAHSE result](./GAHSE/AUDIT-RESULT.md)
- [HSDS result](./HSDS/AUDIT-RESULT.md)
- [ZDAVINCIE result](./ZDAVINCIE/AUDIT-RESULT.md)
- [IVPA result](./IVPA/AUDIT-RESULT.md)

## Confirmed technical findings

### F-01: Consensus-spec reference is not immutable
The proposal links to `https://github.com/ethereum/consensus-specs/tree/decoupled-consensus/specs/_features/dc`. Current EIP-1 requires consensus-specification URLs to use a specific 40-character commit SHA. The attempted lookup of the named branch returned HTTP 404. The intended target commit is unknown and must not be guessed.

### F-02: Mandatory consensus test cases are not supplied
The EIP-8453 Test Cases section is marked TBD. EIP-1 states that test cases are mandatory for consensus changes. This is a material completeness blocker.

### F-03: Protocol specification remains incomplete
The proposal explicitly leaves Ethereum integration, committee selection and stake weighting, timing and lock parameters, vote encoding and aggregation, rewards and penalties, inactivity leak, fork transition rules, and the assumptions supporting the fourfold finality target unresolved.

### F-04: Safety and liveness analysis remains incomplete
The proposal's Security Considerations section includes TBD work for safety, liveness, accountable safety, validator set changes, inactivity leak, network partitions, and resource limits.

### F-05: CI evidence is absent for the audit branch
The fork's CI workflow declares pull-request triggers, but no Actions runs were returned for the inspected audit branch head. The new audit branch therefore has no observed green or red CI result. No full CI pass is claimed.

## Recommended next actions

1. Ask the EIP authors or consensus-spec maintainers to identify the intended immutable specification revision.
2. Keep the upstream EIP reference remediation isolated and minimal; do not substitute an arbitrary commit.
3. Require completion of the consensus specification and executable test vectors.
4. Obtain independent review from consensus/client implementers and reproduce required tests.
5. Capture raw CI logs, tool versions, exact commit IDs, and SHA-256 hashes for the evidence pack.
6. Re-run the four protocols against the completed technical evidence.
7. Consider production only after an independent acceptance and a separate, explicitly scoped production decision.

## Limitations

This is an evidence-based repository and proposal-document audit. It is not a formal verification of consensus algorithms, an economic/security proof, a client interoperability certification, a legal opinion, or a production readiness attestation. No full upstream CI workflow run was observed during this audit.

**Final disposition: WITHHELD.**
