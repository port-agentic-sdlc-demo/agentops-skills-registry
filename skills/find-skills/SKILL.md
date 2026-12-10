---
name: find-skills
description: Discover published agent skills in the organization Port skills registry before building new ones. Use when the user asks how to do a task, wants a skill for X, or plans to create a new skill.
metadata:
  version: "0.1.0"
  team: platform_team
---

# Find skills

Search the organization's **Port skills registry** (`_ai_skill` entities) before duplicating work.

## When to use

- "How do I do X?" where X may already be a skill.
- "Find a skill for …" or "is there a skill that …"
- User wants to **create** a new skill — search first for overlap.

## Workflow

1. List or search `_ai_skill` entities via Port MCP (identifier, title, description).
2. Prefer skills with `publish_status` published and an owning team when those properties exist.
3. Present matches with name, description, and how to load (`load_skill` via Port MCP or install from `fileUrl` / repo path).
4. If nothing fits, say so and offer general help; suggest contributing a new skill to this registry repo.

## Do not

- Assume skills on disk that are not in the Port catalog.
- Recommend deprecated or unpublished skills for production workflows without calling out risk.