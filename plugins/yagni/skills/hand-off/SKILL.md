---
name: yagni-start
description: Hand work agreed in this chat to a YAGNI yak, which plans it, builds it in its own sandbox and opens the pull request. Use when the user says "hand this to YAGNI", "give this to the yak", "let the yak do it", "ship this with YAGNI", or names a ticket to give to a yak.
---

# Hand off to a yak

You and the user have agreed what to build. A YAGNI yak does the build on YAGNI's machines and opens the PR, so the user keeps working here. Your job: package the work, hand it over, give back an id, and stop.

Needs the `yagni` MCP tools (`list_yaks`, `give_ticket`). If they are missing, run `/yagni-setup` instead and stop.

## 1. Package the work

Write it from this conversation. Don't ask the user to restate it, and don't add anything they didn't agree to.

- **Title**: one line, the outcome, not the method.
- **Context**: why, in 2-4 sentences.
- **Plan**: the steps you agreed on, with file paths where you know them.
- **Acceptance criteria**: a checklist the yak can verify.
- **Out of scope**: what you decided not to do.
- **Repo**: `owner/name` from `git remote get-url origin`.

If the work is still open-ended (a choice between approaches, research, "figure out why"), say so and suggest settling it here first. A yak does best with a clear, bounded ticket.

If the user names an existing Linear or Jira ticket, skip packaging and go to step 3 with that key.

## 2. File the tracker ticket

A yak takes a Linear or Jira ticket. Create one with the title and the packaged body (Context / Plan / Acceptance criteria / Out of scope / Repo) using the Linear or Jira tools you have. Use the team or project the user names, otherwise the one their recent tickets are in; ask once if you can't tell.

No Linear or Jira tools: tell the user that a yak needs one of them connected, and stop.

## 3. Pick the yak and give it the ticket

1. Call `list_yaks`. Only a yak with `canGiveTickets: true` can take the ticket; that is `give_ticket`'s own test. Among those, prefer the ones whose `repositories` name the repo (that list is for display and can differ from what `give_ticket` counts, so never drop a yak on it alone).
   - One fits: use it.
   - Several fit, or none names the repo: use the one the user named before; otherwise list them with their repositories and ask once.
   - No yak has `canGiveTickets: true`: say why, from each yak's line (paused, several repositories, not yours).
2. Call `give_ticket` with `yak` = the yak's id and `ticket` = the tracker key.
3. If it refuses, show its sentence as it is. Don't try another yak unless the user picks one.

## 4. Report, then stop

Three lines:

- `<yak> took <tracker key> as <YAGNI id>`, plus the tracker link (and the YAGNI link if the answer has `url`).
- Whether the plan started or waits (`planWaitsOn: room` = it starts when a running ticket finishes; `repo_choice` = someone picks the repo under Needs you in YAGNI).
- "Ask me how <YAGNI id> is doing whenever you like."

Then go back to what the user was doing.
