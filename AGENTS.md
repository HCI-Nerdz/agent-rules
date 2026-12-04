# HCI-Nerdz org overlay

Shared rules and Cursor skills live in **dev-centr/agent-rules**. This repo is the org overlay only - it does not vendor a snapshot.

When assembling context for this org's repos, resolve:

- `AGENT_RULES_PATH` = `$CODE_ROOT/github.com/dev-centr/agent-rules`
- Org overlay = this `AGENTS.md`

Shared changes: PR `dev-centr/agent-rules`. Org-only: commit here.

## Docs template

- `DOCS_TEMPLATE`: https://github.com/dev-centr/agent-rules/blob/main/templates/docs-default.md
- Clone path: `templates/docs-default.md` inside `dev-centr/agent-rules` (workspace-relative `dev-centr/agent-rules/templates/docs-default.md` when the hive root is the workspace).
- This org uses the suggested default. Replace the URL to choose a different template. Do not paste the template body here.
- When you apply this template, or when someone asks what this org's docs rules are, link the template file in chat (workspace-relative markdown link when the canonical clone is in the workspace; otherwise the URL above).

## Demo theme

Live demos use the demo theme and the DEMO band, not the marketing page palette.

Canonical style file, relative to this overlay: `../HCI-Nerdz.github.io/src/styles/demo-theme.css`.

Apply that file. Do not paste it into this note or into a skill body. Standalone demo repos vendor a copy and refresh it from that file. Do not edit the vendor copy in place. The product window stays inside the band, in the product palette. The band keeps 50px from its top boundary to the live surface. The DEMO label sits inside that 50px and is not added again. Below the surface, the band keeps 50px outside the window frame.
