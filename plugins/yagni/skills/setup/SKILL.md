---
name: yagni-setup
description: Check that Claude Code can work with YAGNI's yaks and fix what's missing — the YAGNI connection, the access token, a yak for this repo, and a Linear or Jira connection. Use when the user says "set up YAGNI", "connect my yak", "is YAGNI working?", or when another YAGNI skill finds the yagni tools missing.
---

# Set up YAGNI

Go through these in order and stop at the first one that fails, with the fix for it.

1. **The YAGNI connection.** Are the `yagni` MCP tools (`list_yaks`, `give_ticket`, `get_ticket`) available?
   - No: the token was probably not entered at install, or Claude Code was not restarted after it. Tell the user to run `/plugin configure yagni@yagni-app`, paste a token from https://yagni.app/settings/you, restart Claude Code, and run `/yagni-setup` again.
   - In the Claude desktop app, `/plugin configure` opens the connectors window, so tell the user to run `claude` in a terminal and run `/plugin configure yagni@yagni-app` there. The token is then saved for the desktop app too.
   - Never ask the user to paste the token into this chat, and never write it into a file.
2. **The token works.** Call `list_yaks`.
   - Unauthorized: the token was revoked or belongs to another environment. Same fix as step 1, with a new token.
   - "Yaks are not on for this workspace": the token was made in a workspace without yaks. Make the token in the workspace your yaks live in.
3. **A yak for this repo.** Find the repo with `git remote get-url origin` (`owner/name`). In `list_yaks`, look for a yak where `canGiveTickets` is true and `repositories` contains it.
   - None: say why, from each yak's line (paused, several repositories, not yours), or that the user should hire a yak for this repo at https://yagni.app.
4. **A tracker.** A yak takes a Linear or Jira ticket. Check that Linear or Jira tools are available here.
   - Neither: tell the user to connect the Linear or Jira MCP server in Claude Code.

When all four pass, say in one line which yak will take work from this repo, and that "hand this to YAGNI" now works.
