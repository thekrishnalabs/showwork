<p align="center"><img src="assets/showwork.svg" width="780" alt="ShowWork — Show your work. Not your pedigree."></p>

<p align="center"><strong>Privacy-first work evidence verification for skill-first hiring</strong></p>
<p align="center">INCURSION 2027 · Rogue Protocol · RP-4 · KrishnaLabs</p>

> **Status: idea-stage proposal.** This repository documents a planned prototype, not a deployed product or validated fraud detector.

## The problem

Résumés and credentials describe skills, but reviewers have limited evidence of how work was produced. Raw activity logs can be intrusive and difficult to review.

## Our proposal

ShowWork turns consented, selected work-session evidence into a verifiable record. Provenance and consistency checks surface suspicious or uncertain patterns for human review. Employers can verify the signature and see only authorized fields.

## Proposed workflow

1. Student selects a session and grants scoped consent.
2. An adapter imports permitted evidence (Rings integration subject to sponsor documentation).
3. Deterministic checks and a constrained agent examine inconsistencies.
4. Uncertain evidence is escalated for human review.
5. An authorized issuer signs the approved record using Ed25519.
6. Employers verify the record and receive selectively disclosed information.

A signature verifies integrity and issuer authenticity under a trusted key; it does **not** independently prove authorship, competence or the truth of every underlying claim.

## Explore the design

| Document | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Agent, evidence pipeline, trust boundaries and verification |
| [Privacy and security](docs/privacy.md) | Consent, disclosure, threat model and safeguards |
| [Demo and evaluation](docs/demo-plan.md) | Synthetic cases and measurable acceptance targets |
| [Roadmap](docs/roadmap.md) | Implementation milestones and dependencies |
| [References](docs/references.md) | Research, official problem statement and standards |

## Proposed stack

React + TypeScript, relational storage, bounded agent tools, SHA-256 and Ed25519. Hermes Agent is a candidate orchestration harness subject to integration review.

## Project status

- [x] Idea and design documentation
- [ ] Sponsor interface confirmation
- [ ] Prototype implementation
- [ ] Synthetic evaluation and demo

## Team

**KrishnaLabs** · Shri Vishwakarma Skill University, Palwal, Haryana, India.

No real student telemetry or secrets belong in this public repository. No software license has been selected.
