---
name: fluxdesk-add-a-space
description: Help the user add a FluxDesk Space to this Codex connection when a call returns out_of_scope (遇到 out_of_scope 时怎么让用户加空间). Use when any FluxDesk tool answers out_of_scope or the user asks why Codex cannot see a Space.
metadata:
  short-description: Add a Space after out_of_scope
---

# Add a Space after out_of_scope

`out_of_scope` means this connection does not include that Space. It is not an error to work around.

## Steps
1. Call `explain_ai_access` (pass the tool name you tried) and read its reason.
2. If the Space is simply not selected for this connection, tell the user:
   - run `codex mcp login fluxdesk`;
   - in the FluxDesk page that opens, tick the Space and approve;
   - start a new Codex session, then ask again.
3. If the user is not a member of that Space, or the Space does not allow members' own AI, say so plainly:
   only a Space administrator can change that, in FluxDesk.
4. Stop after explaining. Do not retry the call, switch Spaces or look for another way in.

## Rules
- Never ask for, paste or store a token or password. Sign-in happens only in the FluxDesk page.
- Codex acts as the user and never sees more than the user can see in that Space.
