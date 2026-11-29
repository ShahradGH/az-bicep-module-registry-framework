---
adr_id: ADR-XXXX
title: "<Concise Decision Title>"
lifecycle_state: PROPOSED # ACTIVE | EVOLVED | SUPERSEDED | EXPIRED | PROPOSED
status: "Proposed" # Human-readable lifecycle label (e.g. Ratified — Production BAU Live | Evolved into ADR-YYYY | Superseded by ADR-YYYY | Expired — Pilot Torn Down)
date: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
owner_dept: Architecture # Architecture | Treasury | Operations | Legal | Product | Catalyst
initiative_ref: SOV-INIT-XXX
supersedes: null
superseded_by: null
evolved_into: null
change_reason: "<Why this decision was ratified, evolved, superseded, or expired.>"
summary: "<One-sentence summary of the ratified architectural ruling or veto.>"
---

# ADR-XXXX: <Concise Decision Title>

## Context & Problem Statement
<What architectural, operational, or governance problem is being solved? State constraints explicitly so a zero-context Goldfish reviewer can evaluate this without chat history.>

## Ratified Decision (The Elephant Record)
<What was decided? Include concrete contracts, boundaries, and non-negotiable invariants.>

## Lifecycle Lineage & Evolution Notes
- **Current State:** `PROPOSED`
- **Supersedes / Superseded By / Evolved Into:** `null`
- **Why It Changed / Evolved:** <Record what shifted in architecture, cost, legal posture, or platform maturity so future reviews never re-litigate closed ground.>

## Gatekeeper Rulings & Vetoes
- **CFO (Treasury):** <£0.00 spend / cost cap notes>
- **COO (Operations):** <Cloudflare PaaS cost ceiling, zero-SCAN D1, R2 ops, workers_dev=false, runtime constraints>
- **CCO (Legal & IP):** <Clean-room / zero-leak / Prior Works & Phase-2 UK blackout boundaries>
- **CTO (Architecture):** <6-Pillar / testability / drift constraints>

## Cold Goldfish Audit Checklist
- [ ] Reviewed by an isolated zero-context subagent (`invoke_subagent`) against repo files only.
- [ ] Pre-receipt `git diff` verified against this ADR before emission of `contracts/bus/03-receipts/`.
