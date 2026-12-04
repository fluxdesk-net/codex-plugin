# FluxDesk plugin for Codex

Work your FluxDesk Spaces from Codex: your work items and next steps, hand-ins with evidence for you to confirm,
Space progress and open decisions. Codex signs in with OAuth in your browser; you pick the Spaces. No key or token
is stored in this repository or copied by hand.

## Install

```bash
codex plugin marketplace add fluxdesk-net/codex-plugin
codex plugin add fluxdesk@fluxdesk
```

If Codex does not open the FluxDesk authorization page by itself, run `codex mcp login fluxdesk`, choose the
Spaces and select Allow, then start a new Codex session.

## What is inside

- `.agents/plugins/marketplace.json`: this marketplace, with one plugin.
- `plugins/fluxdesk/.codex-plugin/plugin.json`: the plugin.
- `plugins/fluxdesk/.mcp.json`: the FluxDesk MCP server, `https://my.fluxdesk.net/mcp`, signed in with OAuth.
- `plugins/fluxdesk/skills/`: my work and next steps; hand in with evidence; Space progress and decisions;
  adding a Space when Codex answers out_of_scope.

Codex acts as you and never has more access than you have in a Space. Hand-ins are submitted only after you
confirm; acceptance and decisions stay with people.

Help: https://my.fluxdesk.net/help/ai-platform/codex-plugin · Contact: hi@fluxdesk.net
