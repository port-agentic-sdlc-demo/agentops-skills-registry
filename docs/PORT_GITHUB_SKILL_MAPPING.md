# Port GitHub integration — skill mapping

Add this **`kind: skill`** resource to integration **`nilay-git-agentic`** in org **agentic-sdlc-demo**, then **Save & Resync**.

Append to the existing `resources` array (do not remove organization, repository, file, pull-request, etc.).

Use **`query: 'true'`** and scope with **`paths`** only (same as [Port’s skills registry guide](https://docs.port.io/guides/all/setup-skills-registry/)). Do **not** filter by `.__repository.name` in `query`: **Test config** uses a fixed sample skill that is not from `agentops-skills-registry`, so that filter always shows *Selector query is false* even when live sync would work.

Only this repo has `skills/**/SKILL.md` today, so path globs are enough for the demo. If you add skills in other repos later, narrow paths or add repo scoping when the UI/schema supports it (mirror the `file` kind `files.repos` pattern).

```yaml
- kind: skill
  selector:
    query: 'true'
    includeSkillFolder: true
    paths:
      - path: skills/**/SKILL.md
        excludeArchived: false
  port:
    entity:
      mappings:
        identifier: .__repository.full_name + "/" + .skill.skillMdPath
        title: .skill.name
        blueprint: '"_ai_skill"'
        team: '[.skill.frontmatter.metadata.team // empty]'
        properties:
          name: .skill.name
          description: .skill.description
          instructions: .skill.instructions
          files: .skill.files // []
          license: .skill.frontmatter.license
          compatibility: .skill.frontmatter.compatibility
          allowed_tools: .skill.frontmatter["allowed-tools"]
          metadata: .skill.frontmatter.metadata
          fileUrl: .__repository.html_url + "/blob/" + .__branch + "/" + .skill.skillMdPath
          version: .skill.frontmatter.metadata.version // "0.1.0"
          publish_status: '"published"'
          expose_through_port_ai: "true"
          expose_through_port_mcp: "true"
```

Reference: [Set up a skills registry](https://docs.port.io/guides/all/setup-skills-registry/)

## Test config vs live sync

| Kind | Common test message | Meaning |
|------|---------------------|---------|
| **skill** | Selector query is false | Sample skill in **Test config** did not pass your `query` filter (if any). Use `query: 'true'`. |
| **file** | Core field misconfigurations… | Sample **file** in **Test config** is not a `services/**/service.yml` under `port-agentic-sdlc`. Your **file** mapping is unchanged; check **service** entities after resync instead. |

After **Save & Resync**, confirm `_ai_skill` entities whose identifiers start with `port-agentic-sdlc-demo/agentops-skills-registry/skills/`.

## `_ai_skill` blueprint extensions

The org should already have: `fileUrl`, `version`, `publish_status`, `cliInstall` (calculation).

## Team metadata

Skills use `metadata.team` in frontmatter. It must match a **Port team entity identifier** (Settings → Teams), not a display name. In **agentic-sdlc-demo** the Platform team is **`platform_team`** (`Platform Team`). Integrations cannot auto-create `_team` entities (protected blueprint)—if the identifier is wrong, sync fails with *Cannot create missing related entities for protected blueprints*.

To skip ownership until teams are set up, remove the `team:` line from the mapping (skills still ingest; they just have no owning team).