# Stage 08 — SAR Filing

## Purpose

Manages the full SAR process from internal referral through to external filing with the relevant Financial Intelligence Unit (FIU). Only triggered when Stage 07 disposition is `sar_referral`. The MLRO (or Deputy MLRO) has final authority on all external SAR filings.

## What This Stage Does

1. Prepares a high-quality Internal Suspicious Activity Report (ISAR) for MLRO review
2. Manages the MLRO review and approval workflow
3. Files the external SAR with the relevant FIU (NCA/UKFIU, FinCEN, or equivalent)
4. Manages DAML (Defence Against Money Laundering) consent requests where applicable
5. Records filing reference and post-filing obligations

## Critical Compliance Points

- The MLRO must independently review and approve or reject the ISAR — delegation to the case analyst is not permitted
- SAR narrative quality must meet NCA/UKFIU actionable intelligence standards
- DAML must be sought for any in-flight transaction suspected of involving criminal property
- The 7-day / 31-day moratorium period must be tracked and the transaction must not be executed without consent or expiry of the moratorium

## Downstream

On completion → Stage 09 (Post-Disposition Actions)
