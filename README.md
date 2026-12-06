<div align="center">

<img src="assets/showwork.svg" alt="ShowWork — Show your work. Not your pedigree." width="100%">

<br>

**Verifiable work evidence. Privacy by design. Skills before pedigree.**

[Product concepts](docs/product.md) · [Architecture](docs/architecture.md) · [Privacy & security](docs/privacy.md) · [Evaluation](docs/demo-plan.md) · [Roadmap](docs/roadmap.md) · [References](docs/references.md)

`INCURSION 2027` &nbsp; `ROGUE PROTOCOL · RP-4` &nbsp; `IDEA STAGE`

</div>

---

## Make real work count.

A résumé tells a reviewer what someone claims to know. ShowWork proposes a way to review evidence of what they have actually worked on, without exposing their entire digital life.

ShowWork is a proposed privacy-first agentic workflow for turning selected, consented work-session evidence into a signed skill record.

| Evidence-first | Privacy-first | Human oversight |
| :--- | :--- | :--- |
| Check provenance and consistency. Surface reasons, not opaque scores. | Keep identity hidden by default. Disclose only authorized fields. | Route ambiguous evidence to a reviewer. No automatic hiring verdict. |

## A closer look at the product

<a href="docs/product.md"><img src="assets/concept-student.svg" alt="Static student workspace concept" width="100%"></a>

| Evidence review | Employer verification |
| :--- | :--- |
| <a href="docs/product.md"><img src="assets/concept-review.svg" alt="Static review workspace concept" width="100%"></a> | <a href="docs/product.md"><img src="assets/concept-employer.svg" alt="Static employer verification concept" width="100%"></a> |

*Illustrative product concepts using fictional evidence, not live application screenshots.*

[Explore the full product concept gallery →](docs/product.md)

## How ShowWork is designed to work

```mermaid
flowchart LR
 A[Select session] --> B[Check evidence]
 B --> C[Agent review]
 C --> D[Policy and human review]
 D --> E[Sign record]
 E --> F[Verify and disclose]
```

1. **Collect** — import selected session evidence with consent, through an adapter whose Rings integration is subject to sponsor documentation.
2. **Evaluate** — run deterministic checks and bounded agent tools. Escalate uncertain findings to human review.
3. **Issue** — an authorized signing service creates a tamper-evident record using Ed25519.
4. **Share** — an employer verifies integrity and sees only the fields authorized for that recipient.

> A signature authenticates the issuer and protects the signed record from tampering. It does not independently prove authorship, competence, or the truth of every source claim.

## Documentation

| Explore | Details |
| :--- | :--- |
| [Product concepts](docs/product.md) | Student, review and employer workflows |
| [System architecture](docs/architecture.md) | Evidence pipeline, agent tools, trust boundaries and signing |
| [Privacy and security](docs/privacy.md) | Consent, selective disclosure, threats and safeguards |
| [Demo and evaluation](docs/demo-plan.md) | Synthetic scenarios, acceptance targets and limitations |
| [Development roadmap](docs/roadmap.md) | Milestones, dependencies and stretch goals |
| [Research and references](docs/references.md) | Problem statement, studies and cryptographic standard |

## Engineering direction

`React` · `TypeScript` · `Relational storage` · `Bounded agent tools` · `SHA-256` · `Ed25519`

Hermes Agent is a candidate orchestration harness, subject to integration review. The signing service is isolated from agent privileges. Public examples will use synthetic evidence only.

## Community and security

[Contribution guidelines](CONTRIBUTING.md) · [Security reporting](SECURITY.md)

## Development status

- [x] Concept and design documentation
- [ ] Sponsor interface confirmation
- [ ] Prototype implementation
- [ ] Synthetic evaluation and demo

**This is an idea-stage repository.** No live service, validated detection accuracy, sponsor integration or production readiness is claimed.

---

<div align="center">

**Built by KrishnaLabs**

Shri Vishwakarma Skill University · Palwal, Haryana, India

*Show your work. Not your pedigree.*

</div>

No software license has been selected. Do not commit real student telemetry or credentials.
