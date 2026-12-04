# Nubint plugins

Use [Nubint](https://nubint.ai) — an AI reviewer for academic writing — from **Codex** and **Claude Code**. Draft and research in your AI app; check what you wrote with Nubint's review engine.

- Verify that every reference in your manuscript is a real paper
- Check that citations support the claims they are attached to
- Run peer review, source-quality, proofreading, tone and AI-writing reviews
- Propose edits to a document open in the Nubint editor — you accept or reject each one

## Install

Paste this into Codex or Claude Code:

    Read https://github.com/nubint/plugins/blob/main/AGENTS.md and install Nubint for this app, then connect my Nubint account.

Or install manually:

| Host | Commands |
| --- | --- |
| Codex | `codex plugin marketplace add nubint/plugins --ref main` then `codex plugin add nubint@nubint-marketplace` |
| Claude Code | `claude plugin marketplace add nubint/plugins` then `claude plugin install nubint@nubint-marketplace` |

Then sign in to Nubint when the app asks (OAuth).

**ChatGPT and Claude (chat apps):** add the connector URL `https://api.nubint.ai/api/v1/mcp` in the app's connector / plugin settings instead.

## Plans

Every tool needs the Plus plan or above — on the Free plan you can connect, and each tool answers with a plan notice. Saving manuscripts, reading and editing your documents and reference verification do not count toward plan limits. Each review uses the manuscript's words from your plan's monthly AI Paper Review words.

The plugin reviews your writing. Paper search and your Nubint library are in the Nubint app.

## Contents

```
.agents/plugins/marketplace.json        Codex marketplace
.claude-plugin/marketplace.json         Claude Code marketplace
plugins/nubint/
  .codex-plugin/plugin.json             Codex plugin manifest
  .claude-plugin/plugin.json            Claude Code plugin manifest
  .mcp.json                             remote MCP server (shared)
  skills/                               workflow skills (shared)
AGENTS.md                               installation guide for agents
```
