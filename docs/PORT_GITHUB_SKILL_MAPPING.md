# Port GitHub integration — skill mapping

Add this **`kind: skill`** resource to integration **`nilay-git-agentic`** in org **agentic-sdlc-demo**, then **Save & Resync**.

Append to the existing `resources` array (do not remove organization, repository, file, pull-request, etc.).

```yaml
- kind: skill
  selector:
    query: '.__repository.name == "agentops-skills-registry"'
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

## `_ai_skill` blueprint extensions

The org should already have: `fileUrl`, `version`, `publish_status`, `cliInstall` (calculation).

## Team metadata

Skills use `metadata.team: platform` in frontmatter. Ensure a Port team identifier **`platform`** exists, or change metadata / mapping to match your teams—or remove the `team` mapping line until teams are configured.