# Decision Admissibility Infrastructure

## Current conceptual classification — December 2026

AI BOS™ is the autonomous constitutional system responsible for Decision Governance, functionally upstream of admissibility (Pre-Admissibility). ADMI™ is the autonomous constitutional system responsible for Decision Admissibility (Admissibility), assessed before execution. DAI integrates the two distinct systems.

Pre-Admissibility here describes the upstream functional position of Decision Governance; it is not a synonym for a specific technical readiness interface or for an admissibility determination. Pre-execution describes timing, not a separate functional classification. An AI BOS™ GO is not an ADMI™ admissibility determination or execution permission.

The systems retain distinct constitutional responsibilities. This conceptual description does not establish validated end-to-end runtime integration.

## Current architecture and historical record

![DAI conceptual responsibilities — December 2026](docs/diagrams/dai-december-2026.svg)

- [AI BOS™ — Decision Governance](docs/architecture/ai-bos-overview.md)
- [ADMI™ — Decision Admissibility](docs/architecture/admi-overview.md)
- [DAI — Integration of distinct constitutional systems](docs/architecture/dai-integration.md)
- [DGR — Decision Governance Review](docs/architecture/dgr-overview.md)
- [Publication provenance — 90 dated LinkedIn references](docs/history/publication-index.md)
- [Governance evolution and historical record](docs/history/README.md)
- [Terminology and architectural evolution](docs/history/terminology-evolution.md)
- [Intellectual and architectural debates](docs/history/intellectual-debates.md)
- [Citation metadata](CITATION.cff)

The historical record separates personal intellectual attribution to George-Adrian Caboc from the institutional TPO/Mona editorial stream. DGR presents the AI BOS™ determination to Management; it is not a constituent engine of DAI.

## Historical conceptual description — March 2026

The following original conceptual description is retained for historical provenance. It is not the current dual-system specification.

Decision Admissibility Infrastructure describes a governance architecture designed to determine whether a decision may enter the execution path before any automated reasoning or operational action occurs.

Most AI governance frameworks focus on monitoring, auditing, or evaluating system behavior after execution.

However, the critical governance boundary exists earlier: at the moment when a proposed decision transitions from proposal to execution.

Decision Admissibility introduces a structural control layer that evaluates whether a decision is admissible to execute under defined organizational constraints.

---

## Core Principle

A decision should not execute merely because it was proposed, documented, or approved.

Execution should occur only after the decision's admissibility has been structurally established.

---

## Architectural Model

The minimal architectural control path is:


### Minimal Control Path

1. Human Authority
2. Decision Proposal
3. Decision Intake Layer
4. Decision Unit Normalization
5. Decision Unit
6. Authority Verification
7. Admissibility Engine
8. Admissibility Verdict  

If admissible:

Execution Gate → Enterprise Systems → Action

If inadmissible:

Execution Block → Rejection

## Decision Unit

Each evaluation begins with a structured representation of the proposed decision called a Decision Unit.

A Decision Unit typically includes:

- decision identity
- actor identity
- authority context
- jurisdiction context
- risk classification
- execution target
- timestamp
- evidence references

This structure allows governance evaluation to occur on formal decision artifacts rather than informal requests.

---

## Deterministic Governance Layer

The admissibility layer evaluates whether a decision satisfies structural conditions required for execution.

These conditions may include:

- authority validation
- jurisdiction validation
- risk boundary evaluation
- capital exposure checks
- evidence completeness

The layer does not perform business reasoning or outcome prediction.

Its purpose is to determine whether execution is structurally permitted.

---

## Fail-Closed Execution

If admissibility cannot be established, execution does not proceed.

Uncertainty results in execution denial rather than silent acceptance.

---

## Scope

Decision Admissibility Infrastructure does not:

- guarantee successful decisions
- replace human authority
- perform predictive reasoning

Its role is limited to determining whether a proposed decision may enter the execution path.

---

## Context

As AI systems move from advisory roles to operational decision environments, governance must shift from descriptive oversight to structural execution control.

Decision Admissibility Infrastructure represents one architectural approach to implementing that control boundary.
## Historical architecture — March 2026

The original public conceptual diagram is retained below as a historical record. It does not represent the current dual-system architecture.

![Historical DAI conceptual architecture — March 2026](IMG_7903.png)

## Governance evolution and historical record

The current conceptual classification is Decision Governance (AI BOS™, upstream or Pre-Admissibility role) and Decision Admissibility (ADMI™, Admissibility role), integrated within DAI. See the [system overview](docs/architecture/system-overview.md) for the distinction between the current conceptual classification and the historical model.

- [Governance history and editorial record](docs/history/README.md)
- [Governance evolution](docs/history/governance-evolution.md)
- [Architectural timeline](docs/history/architectural-timeline.md)
- [Selected editorial record](docs/history/editorial-record.md)

## Status

This repository preserves the original public conceptual description of Decision Admissibility Infrastructure and records its subsequent conceptual evolution. Historical material is not a current implementation specification.

Implementation architecture, evaluation mechanisms, and system components are not included in this repository.

## Intellectual Property and Publication Scope

This repository is maintained as a public conceptual and historical reference. It is not a distribution channel for proprietary implementation materials.

The MIT license file was removed from the default branch on 23 August 2026. This change does not revoke rights validly granted under the previous MIT license for material released under that license.

No new general open-source license is granted by this notice. All rights in newly published original material are reserved to the respective rights holders, except where expressly granted, required by applicable law, or permitted under the applicable GitHub Terms of Service.

Public availability does not imply access to or licensing of unpublished implementation materials.

The author attribution and historical publication record are retained. The historical documentation should not be interpreted as a complete or current implementation specification.

## Citation

Decision Admissibility Infrastructure  
George-Adrian Caboc  
TPO Network  
2026

## Author

George-Adrian Caboc  
TPO Network
