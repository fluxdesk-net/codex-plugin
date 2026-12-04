---
name: fluxdesk-deliver-with-evidence
description: Prepare a FluxDesk work item hand-in with evidence links for the user to confirm (提交交付与证据). Use when the user says a work item is done, wants to hand in results, or wants to attach evidence such as a PR, build or document link.
metadata:
  short-description: Hand in work with evidence
---

# Hand in work with evidence

You prepare the hand-in; the person confirms it; the reviewer decides acceptance. Never say a work item is accepted.

## Steps
1. `get_work_item` for the item, then `get_work_item_delivery_rounds` to read its completion criteria.
2. Collect evidence: HTTPS links only (PR, commit, build, document), each mapped to one completion-criterion key.
   No credentials in links. Links are stored, not fetched.
3. Draft three parts and show them to the user:
   - what was actually done;
   - remaining limitations (write "None" when there are none; empty is refused);
   - evidence links per criterion.
4. Only after the user confirms, call `submit_work_item_delivery`. It works only when the user is the item's
   accepted executor. If it refuses, report the reason and stop.
5. If the user is not the executor, offer `submit_delivery_evidence` instead: it puts the evidence in the owner's
   review queue as review input and does not move the work item.
6. Report what was submitted and that acceptance is the reviewer's decision in FluxDesk.

## Rules
- Do not invent results or evidence. Unknown means ask the user.
- One hand-in per confirmation; never retry a write whose result is unknown. Read the item again first.
