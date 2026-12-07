# System Overview

## Current conceptual architecture — December 2026

AI BOS™ is the autonomous constitutional system responsible for Decision Governance, functionally upstream of admissibility (Pre-Admissibility). ADMI™ is the autonomous constitutional system responsible for Decision Admissibility (Admissibility), assessed before execution. DAI integrates the two distinct systems.

Pre-Admissibility here describes the upstream functional position of Decision Governance; it is not a synonym for a specific technical readiness interface or for an admissibility determination. Pre-execution describes timing, not a separate functional classification. An AI BOS™ GO is not an ADMI™ admissibility determination or execution permission.

DGR — Decision Governance Review presents the AI BOS™ governance determination to Management. It does not issue an independent verdict or grant execution permission. The current conceptual description does not assert validated end-to-end runtime integration.

![Current conceptual responsibilities](../diagrams/dai-december-2026.svg)

Further reading: [AI BOS™](ai-bos-overview.md), [ADMI™](admi-overview.md), [DAI](dai-integration.md), [DGR](dgr-overview.md).

## Historical conceptual control path — March 2026

The original description below is preserved as a historical record, not a current implementation specification.

Decision Admissibility Infrastructure (DAI) defines a structural governance
layer that determines whether a decision may enter the execution path.

The system operates before execution and enforces a fail-closed control boundary.

Core flow:

Human Authority
↓
Decision Proposal
↓
Decision Intake
↓
Decision Unit Normalization
↓
Authority Verification
↓
Admissibility Engine
↓
Verdict

Possible outcomes:

Admissible → Execution Gate → Enterprise Systems → Action

Conditional → Escalation / Additional Authorization

Inadmissible → Execution Block
