---
name: yagni-status
description: Show how a ticket handed to a YAGNI yak is doing — its plan, build, spend, why it stopped, and its pull request. Use when the user asks "how's YAG-123?", "is the PR up?", "what is the yak doing?", "did the yak finish?", or wants to approve or send back a yak's plan.
---

# A yak's ticket: status

Needs the `yagni` MCP tools (`get_ticket`, `list_tickets`). If they are missing, run `/yagni-setup` instead and stop.

## Read it

1. Find the ticket:
   - YAGNI's id from the hand-off (`identifier` in `give_ticket`'s answer): call `get_ticket` with it.
   - A Linear or Jira key: call `get_ticket` with it and `lookup: "tracker"`. YAGNI may number its own tickets with the same prefix, so a bare key can find a different ticket.
   - No key: call `list_tickets` and pick the one that matches this conversation; if several fit, ask.
2. Answer from the `yak` section, in one short block. Lead with whatever needs the user:
   - **Pull request**: `repo#number`, its state, and the link. Lead with it when there is one.
   - **Stopped**: the yak's sentence and its next step, as they are. Don't soften or reword them.
   - **Plan waiting for Go**: its summary and steps.
   - **Building**: the status and the spend so far.
   - **Phase** of the ticket, if nothing above applies.

## Answer the plan gate

Only when the user asks for exactly that answer:

- **Go** (approve the plan, which starts the paid build), **split** (split it into the plan's pieces) or **note** (send it back with their words).
- First read the ticket with `get_ticket`. Then call `answer_gate` with `identifier` (the ticket), `gate_id` (`yak.planGate.gateId`) and `answer`. For Go also pass `plan_id` (`yak.planGate.planId`) and `plan_version_id` (`yak.planGate.planVersionId`); for a note pass `note` with the user's words.
- Answering from Claude Code is off in a workspace until YAGNI turns it on there, because Go spends money. If `answer_gate` is missing or refuses with `gate_answers_off`, tell the user to answer on the yak's page in YAGNI.

Never approve a plan, split it or change a ticket's phase on your own.
