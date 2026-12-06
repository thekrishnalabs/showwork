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
