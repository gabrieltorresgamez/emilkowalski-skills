# emil-skills marketplace

A Claude plugin marketplace that wraps [Emil Kowalski's skills](https://aiforui.dev/skills) ([emilkowalski/skills](https://github.com/emilkowalski/skills), MIT) so they can be added once on claude.ai and used in Claude chat, Claude Desktop and Claude Code.

`.github/workflows/sync-upstream.yml` copies the upstream `skills/` folder every day and commits only when something changed. With **Sync automatically** turned on for this marketplace in Claude, that commit pushes the update to every surface.

## Add it

- **Claude (web / desktop):** Customize → Plugins → Add marketplace → enter `gabrieltorresgamez/emilkowalski-skills`, keep *Sync automatically* on, then install the `emil-skills` plugin.
- **Organization-wide:** Organization settings → Plugins & skills → Marketplaces → Add plugins → Sync from GitHub.
- **Claude Code CLI only:** `/plugin marketplace add gabrieltorresgamez/emilkowalski-skills` then `/plugin install emil-skills@emil-skills`.
