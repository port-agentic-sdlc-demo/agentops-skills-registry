---
name: scorecard-readiness
description: Check scorecard compliance for catalog entities before change or deploy. Use when the user asks if a service is production-ready, what blocks the next maturity level, or whether standards pass.
metadata:
  version: "0.1.0"
  team: platform_team
---

# Scorecard readiness

Encode **organizational standards as data** by reading scorecard results on catalog entities before recommending or executing changes.

## Workflow

1. Identify the target entity (usually a `service`) and its identifier in Port.
2. Read scorecard results from the entity (`scorecards` field) or catalog queries filtered by failing rules.
3. Summarize **current level**, **failing rules**, and **who owns** remediation.
4. If the user plans a deploy or risky change, state whether standards pass and recommend human approval when rules fail.

## Output format

- Current scorecard level and blueprint.
- Bulleted list of failing rules with plain-language impact.
- Suggested next step (fix, exception process, or escalate to platform/security).

## Do not

- Promise real-time enforcement; scorecard stats may refresh on a delay.
- Bypass approval workflows when execution mode requires human sign-off.