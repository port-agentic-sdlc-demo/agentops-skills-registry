---
name: mcp-usage-policy
description: Guide agents to use approved MCP servers and virtual MCP endpoints from the Port registry. Use when connecting tools, requesting new MCP access, or scoping what an agent may call.
metadata:
  version: "0.1.0"
  team: platform_team
---

# MCP usage policy

Agents should use **approved, scoped** tool surfaces—not every tool on a raw MCP server.

## Principles

1. **Registry first** — Prefer MCP servers listed in Port (`_mcp_server`) with platform approval.
2. **Virtual MCP for jobs** — For production-style work, connect to a **virtual MCP server** that exposes only the tools the task needs.
3. **Caller permissions** — Tool calls run as the authenticated user; virtual MCP can narrow access, never widen it.
4. **Request flow** — New external MCP servers go through self-service request and platform review, not ad hoc install in an IDE.

## Workflow

1. When the user needs an integration, search the MCP catalog for an approved server and allowed tools.
2. If none exists, describe the request workflow (justification, owner, tool subset)—do not bypass governance.
3. When executing, prefer read-only catalog tools before mutating workflows or entities.

## Do not

- Add arbitrary third-party MCP URLs without registry approval.
- Use a personal token where a scoped agent identity is required by policy.