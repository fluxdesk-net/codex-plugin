---
name: fluxdesk-space-progress
description: Summarize a FluxDesk Space's progress and open decisions (空间进展与决策). Use when the user asks how a Space or project is going, what needs attention, or which decisions are waiting.
metadata:
  short-description: Space progress and decisions
---

# Space progress and decisions

Summarize the Space's work, not its people. No member rankings, activity counts or performance comments.

## Steps
1. `list_my_projects` to find the Space; confirm with the user when the name is ambiguous.
2. `get_project_overview` for the Space announcement, items needing attention (awaiting acceptance, blockers,
   overdue) and the current milestone.
3. For a decision the user names, read it with `get_decision` or `get_project_decision_review`.
4. Answer: where things stand, what needs attention, which decisions are open and who decides them.

## Rules
- Reading only. You cannot approve a proposal or adopt a draft; decisions stay with people.
  When the user's own judgment is needed, ask them directly.
- Quote only what the tools return; say when something is not visible to this connection.
- `out_of_scope` means the Space is not in this connection: follow `fluxdesk-add-a-space`.
