# YAGNI for Claude Code

Plan with Claude Code as usual. When the work is clear, say "hand this to YAGNI": a yak takes it, builds it on YAGNI's machines and opens the pull request, while you keep working.

## Install

1. Create an access token at https://yagni.app/settings/access-tokens, in the workspace your yaks live in.
2. In Claude Code:

   ```text
   /plugin marketplace add YAGNI-App/claude-plugins
   /plugin install yagni@yagni-app
   ```

   Paste the token when asked. It is kept in your system's secure storage.
3. Restart Claude Code, then run `/yagni:setup` to check everything is connected.

You also need Linear or Jira connected in Claude Code: a yak takes a Linear or Jira ticket.

## Use

| Say | What happens |
| --- | --- |
| "hand this to YAGNI" (`/yagni:hand-off`) | Claude writes up what you agreed, files the ticket, gives it to the yak for this repo and answers with its id. |
| "how's YAG-123?" (`/yagni:status`) | The ticket's plan, build, spend, why it stopped, and its pull request. |
| "approve the plan" | Only when you ask: Go, split or send back the yak's plan. Works where your workspace has answering from Claude Code turned on (ask YAGNI); otherwise answer on the yak's page. |
| `/yagni:setup` | Checks the connection, the token, a yak for this repo and a tracker. |

## Change the token

```text
/plugin configure yagni@yagni-app
```

---

This repository is published from YAGNI's main repository. Please report problems at https://yagni.app.
