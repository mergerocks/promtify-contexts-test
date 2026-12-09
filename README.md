# Promtify Contexts for Claude

[Українська](README.uk.md)

Use the **Save**, **Use**, and **Update** skills to work with your team's contexts in Claude. This test catalog includes the Promtify MCP connector. Sign in to choose which workspace Claude can access. [Open the Promtify test workspace](https://promtify-app-env-contexts-integration-merge.vercel.app/contexts-concept)

## Connect in Claude Chat or Desktop

1. Open [Claude Plugins](https://claude.ai/plugins) and choose **Add → Add marketplace → Add from a repository**.
2. Paste `https://github.com/mergerocks/promtify-contexts-test` and select **Sync**.
3. Open **Promtify Contexts** and select **Add**. Under **Connectors**, select **Connect**. Claude fills in the test server address.
4. Select **Continue → Add**, sign in to Promtify, choose your test workspace, and approve access. Read access lets you find and use contexts. Enable publishing to save or update a context.

When the connector shows **Connected**, start a new chat and ask Claude to work with a context.

| Skill | Try it |
| --- | --- |
| Use | “Use our onboarding context to plan a new teammate’s first day.” |
| Save | “Draft a team context from this conversation and show it to me for review.” |
| Update | “Update our onboarding context with today’s decisions and show me the changes.” |

To check the connection for free, ask Claude to list the titles of the contexts you can access. An empty list is a valid result for an empty workspace. Downloading or publishing uses credits, and the skill asks for approval before each paid action.

## Install from the terminal in Claude Code

```sh
claude plugin install promtify-contexts --marketplace https://github.com/mergerocks/promtify-contexts-test.git
```

Start a new Claude Code session, open `/mcp`, select Promtify, and sign in to your test workspace.
