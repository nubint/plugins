---
name: nubint-onboarding
description: Connect to Nubint and introduce what it does. Use when the user installs or first uses the Nubint plugin, asks what Nubint can do, or asks to check that the connection works. Do not use for an actual review or edit request — use the matching workflow skill.
---

# Start with Nubint

Use only this plugin's `nubint` MCP connection. Authenticate through the host's supported connection flow (OAuth in the browser). Never ask the user to paste a password, token or API key into the conversation. If a tool you expect is missing from discovery, say so; do not invent a replacement call.

## Check the connection

1. Call `get_credits`. It does not count toward plan limits and confirms both the login and the plan: it returns the `plan` and what is left this month.
2. If it fails with an authentication error, guide the user through the host's Connect / Authorize step for this plugin and try again once they finish. Do not loop the login.

Do not create a document or review just to test the connection.

## Introduce Nubint (in the user's language)

Nubint is an AI reviewer for academic writing. The user drafts and researches in their AI app; Nubint's review engine checks what they wrote. Through this plugin you can:

- **Check a manuscript** — verify that every reference is a real, findable work (`run_manuscript_check` with `checks: ["reference_verification"]`, does not count toward plan limits); flag weak sources and sentences that read machine-written (`source_quality`, `ai_phrasing`).
- **Review a manuscript** — save it as a Nubint document (`save_manuscript`) and run Nubint's reviews: peer review, claim credibility (do the citations support the claims), source quality, proofreading, tone, AI-writing detection (`start_review`). See the nubint-manuscript-review skill.
- **Edit a document side by side** — the user keeps the document open in the Nubint editor; you read it (`read_document`) and propose edits (`edit_document`) that appear there as suggestions to accept or reject. See the nubint-document-edit skill.

This plugin does not search for papers. Paper search and the user's Nubint library are in the Nubint app.

Plans: every tool needs the Plus plan or above. On the Free plan every tool, `get_credits` included, answers with a plan notice — that still shows the connection works; relay it as it is and suggest upgrading. Each review uses the manuscript's words from the plan's monthly AI Paper Review words; saving, listing, reading and editing documents and reference verification do not count.

State that nothing was created and no plan limit was used by this introduction. Offer two or three example requests that fit what the user is working on (for example their open `.tex` or `.md` manuscript).
