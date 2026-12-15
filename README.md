# AgentOps skills registry

Organization skills for AI agents and coding assistants, synced into Port as `_ai_skill` entities.

## Layout

Each skill is a folder under `skills/<skill-name>/` with a required `SKILL.md` (YAML frontmatter + markdown instructions). Optional supporting files live in the same folder and are ingested when the GitHub integration mapping uses `includeSkillFolder: true`.

## Conventions

- **name** — lowercase with hyphens (matches folder name).
- **description** — when an agent should load this skill (used for discovery).
- **metadata.version** — semver string for the registry.
- **metadata.team** — optional Port **team entity identifier** (e.g. `platform_team`), not the team display name.

## Port

This repository is the source of truth for skills in the **agentic-sdlc-demo** Port org. After merge to `main`, the GitHub integration resyncs `SKILL.md` files into the skills registry.

## Install locally (optional)

From a skill’s entity page in Port, use the calculated install command, or:

```bash
npx skills add https://github.com/port-agentic-sdlc-demo/agentops-skills-registry/tree/main/skills/<skill-name>
```
<!-- Factory demo: stable PR for AgentOps implementer stub (Option A). -->

