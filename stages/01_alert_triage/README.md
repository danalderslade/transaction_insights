# Stage 01 — Alert Triage and Queue Assignment

## Purpose

This is the entry point of the investigation pipeline. The agent receives a raw alert payload from the transaction monitoring system and performs the initial assessment needed to route the case correctly before any investigation begins.

## What This Stage Does

1. Validates the incoming alert is not a duplicate of an already-open case
2. Determines the investigation priority based on risk score, rule category, and customer risk profile
3. Sets the SLA deadline for the full investigation
4. Assigns the case to the appropriate analyst queue (Level 1, Level 2, or sanctions specialist)
5. Creates the case record and initialises the audit trail

## Inputs

- Raw TM alert payload (`alert.schema.json`)

## Outputs

- Validated, deduplicated, prioritised alert
- Case ID and SLA deadline
- Queue assignment and priority classification

## Key Decision: Priority Scoring

| Condition | Priority Assigned |
|---|---|
| Sanctions-related rule fired | Critical |
| Risk score ≥ 80 OR PEP customer | High |
| Risk score 50–79 OR prior SAR on file | Medium |
| Risk score < 50, no prior history | Low |

## Downstream

On completion → Stage 02 (Initial Alert Review)
