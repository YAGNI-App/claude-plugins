# YAGNI for Claude Code

Plan with Claude Code as usual. When the work is clear, say "hand this to YAGNI": a yak takes it, builds it on YAGNI's machines and opens the pull request, while you keep working.

## Install

1. Create an access token under Settings › You › Access tokens (https://yagni.app/settings/you), in the workspace your yaks live in.
2. In Claude Code:

   ```text
   /plugin marketplace add YAGNI-App/claude-plugins
   /plugin install yagni@yagni-app
   ```

   Paste the token when asked. It is kept in your system's secure storage. If you were not asked (the Claude desktop app does not ask), run `claude` in a terminal and set it there with `/plugin configure yagni@yagni-app`.
3. Restart Claude Code, then run `/yagni-setup` to check everything is connected.

You also need Linear or Jira connected in Claude Code: a yak takes a Linear or Jira ticket.

## Use

| Say | What happens |
| --- | --- |
| "hand this to YAGNI" (`/yagni-start`) | Claude writes up what you agreed, files the ticket, gives it to the yak for this repo and answers with its id. |
| "how's YAG-123?" (`/yagni-status`) | The ticket's plan, build, spend, why it stopped, and its pull request. |
| "approve the plan" | Only when you ask: Go, split or send back the yak's plan. Works where your workspace has answering from Claude Code turned on (ask YAGNI); otherwise answer on the yak's page. |
| `/yagni-setup` | Checks the connection, the token, a yak for this repo and a tracker. |

## What it sends, and where

The plugin runs no code of its own: it is three skills and a connection to YAGNI's MCP server at `https://yagni.app/mcp?client=claude-code-plugin`. The query string keeps Claude Code from mistaking it for the YAGNI connector on claude.ai, which has a different set of tools.

- **To YAGNI** (`yagni.app`), with your access token in the `Authorization` header: the tracker key of the ticket you hand off, the yak it goes to, and, when you ask, your answer to a yak's plan. Status questions read the ticket back from YAGNI.
- **To your Linear or Jira**, through the tracker tools you already have in Claude Code: the ticket's title and body (context, plan, acceptance criteria, out of scope, and the repository from `git remote get-url origin`).
- Nothing else leaves your machine, and the plugin reads no credentials from your environment. The token is kept in your system's secure storage.

What YAGNI keeps and for how long: https://yagni.app/privacy.

## Change the token

```text
/plugin configure yagni@yagni-app
```

Run it in Claude Code in a terminal. In the Claude desktop app this command opens the connectors window instead.

---

This repository is published from YAGNI's main repository. Please report problems at https://yagni.app.
