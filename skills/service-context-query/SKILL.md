---
name: service-context-query
description: Query the Port catalog for service ownership, repositories, dependencies, and related context. Use when asked who owns a service, what repo backs it, or how entities relate in the context lake.
metadata:
  version: "0.1.0"
  team: platform_team
---

# Service context query

Use this skill when the user needs **grounded** answers from the Port catalog, not guesses from a single GitHub or Jira view.

## Workflow

1. Confirm which **service** (or repository name) the user means.
2. Use Port MCP catalog tools to load the `service` entity and its relations (team, repository, dependent services if modeled).
3. Answer in terms of **ownership**, **criticality/tier** if present, and **linked systems**.
4. If data is missing, say what is missing in the catalog instead of inferring.

## Output format

- Lead with the owning team and service identifier.
- List related repos and key properties (language, tier, status).
- Note scorecard level only if the user asks about readiness or standards.

## Do not

- Invent owners from CODEOWNERS alone when Port has a different owner of record.
- Call unapproved external MCP servers when Port MCP can answer the question.