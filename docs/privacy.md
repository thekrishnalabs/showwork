# Privacy and security

Proposed safeguards for the MVP:

- Explicit consent for selected sessions; data minimization at ingestion.
- Exclude passwords, private messages, keystrokes and raw screen recordings.
- Preview evidence before sharing; blind review by default.
- Identity disclosure only through authenticated, recipient-bound, expiring grants.
- Access history, correction, appeal and future-access revocation. Previously downloaded copies cannot be recalled.
- Synthetic examples only in public Git; no real telemetry or private keys.

| Threat | Proposed safeguard |
|---|---|
| Record tampering | Signed canonical envelope and trusted issuer key |
| Padded or scripted work | Explainable signals and human review |
| Copied artifact | Provenance checks; no plagiarism verdict from similarity alone |
| Prompt injection | Treat inputs as data, restrict tools |
| Unauthorized disclosure | Server authorization and audit log |
| Key compromise | Restricted signer, rotation and revocation |
| Biased inference | False-positive analysis, appeal and no automated hiring verdict |

Retention and deletion policy require validation before a real-user pilot.
