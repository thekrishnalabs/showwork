# Proposed architecture

Status: design only; implementation and benchmarks pending.

```mermaid
flowchart LR
 A[Consented session] --> B[Evidence adapter]
 B --> C[Provenance and rule checks]
 C --> D[Constrained review agent]
 D --> E[Human review when uncertain]
 D --> F[Policy gate]
 E --> F
 F --> G[Restricted signing service]
 G --> H[Verification page]
 I[Recipient-bound disclosure] --> H
```

- Rings adapter: import permitted session metadata and artifact references, subject to sponsor documentation.
- Evidence pipeline: schema validation, source attribution, hashing and deduplication.
- Agent: bounded read-only tools, consistency checks and evidence-linked explanations. Treat artifact content as untrusted data, not instructions.
- Review: escalate ambiguous cases; never automatically reject an applicant based on a model score.
- Issuer: canonical serialization, SHA-256 digests, Ed25519 signatures, protected keys.
- Verifier: check trusted issuer key, signature, expiry and revocation status.
- Disclosure service: enforce authenticated recipient-bound grants on the server.

Candidate stack: React, TypeScript, relational storage, constrained LLM tools, standard crypto libraries. Hermes Agent is an orchestration candidate subject to integration review.

A signature establishes issuer authenticity and record integrity under a trusted key, not authorship, competence or truth of every claim. The agent cannot sign, grant access or override review policy.

## Trust boundaries

| Boundary | Input | Enforcement |
| --- | --- | --- |
| Capture → evidence store | Selected session metadata and artifact references | Consent scope, schema validation, tenant isolation |
| Evidence → agent | Minimized evidence references | Read-only tools, input treated as data, bounded execution |
| Agent → policy | Findings, uncertainty and supporting references | Deterministic issuance rules; human review when required |
| Policy → signer | Approved canonical record | Service authorization, restricted signing keys |
| Employer → disclosure | Authenticated recipient and record identifier | Server-side field-level grant, expiry, revocation and audit |

## Record lifecycle

```mermaid
stateDiagram-v2
 [*] --> Selected
 Selected --> Consented
 Consented --> Checked
 Checked --> NeedsReview
 Checked --> Approved
 NeedsReview --> Approved
 NeedsReview --> NotIssued
 Approved --> Issued
 Issued --> Revoked
```

The proposed signed envelope includes a version, record identifier, evidence digests, approved skill summary, issuer key identifier, issuance time and applicable validity information. Do not sign raw private identity fields into a public envelope. Recipient-specific identity disclosure must remain separately access-controlled. Canonical encoding and verification policy must be specified and tested during implementation.

## Acceptance gates

- Verify a valid synthetic record and reject a modified record.
- Fail closed on unknown or revoked issuer keys.
- Keep an ambiguous case in review until a human decision.
- Verify blind review and recipient-specific disclosure using separate authenticated test identities.
- Record audit events without leaking sensitive content.

No production infrastructure, live sponsor integration or completed benchmark is implied.
