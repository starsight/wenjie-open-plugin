# Wenjie Open Plugin

Shared Codex plugin marketplace for Wenjie's reusable workflows.

## Plugins

- `obsidian-workflows`: Codex skills for maintaining Obsidian vault workflows.
  - `flomo-obsidian-mirror`: Mirror flomo HTML exports into Obsidian as a backup and search layer.

## Install

Clone this repository, then add the repository root as a Codex plugin marketplace:

```bash
codex plugin marketplace add /path/to/wenjie-open-plugin
```

After adding the marketplace, install `obsidian-workflows` from the Codex app.

## Layout

```text
.agents/
  plugins/
    marketplace.json
plugins/
  obsidian-workflows/
    .codex-plugin/
      plugin.json
    skills/
      flomo-obsidian-mirror/
        SKILL.md
```
