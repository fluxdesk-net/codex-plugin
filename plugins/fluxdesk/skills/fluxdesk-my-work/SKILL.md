---
name: fluxdesk-my-work
description: List the user's own FluxDesk work items and suggest the next step (我的工作项与下一步). Use when the user asks what they should work on, what is due, or what is waiting for them in FluxDesk.
metadata:
  short-description: My work items and next steps
---

# My work items and next steps

Read only the signed-in person's own work. Never rank, compare or summarize other members' activity.

## Steps
1. Call `whoami` once to confirm the account and which Spaces this connection covers.
2. Call `list_my_tasks` (default role: assignee). Use `role: "reviewer"` for items waiting for the user's acceptance.
3. For a Space, `get_project_overview` returns `next_for_you`: the user's own next actions in that Space.
4. Open one item with `get_work_item` before suggesting work on it.
5. Answer with a short list: title, Space, status, due date, and one concrete next step each.

## Rules
- Suggest; do not change status, assignee or due dates unless the user asks for that exact change.
- If a call returns `out_of_scope`, follow the `fluxdesk-add-a-space` skill.
- If FluxDesk tools are missing, ask the user to run `codex mcp login fluxdesk` and start a new session.
