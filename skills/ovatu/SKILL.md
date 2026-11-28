---
name: ovatu-cotlet
description: Connect Ovatu to Claude Code, ChatGPT and any AI agent through Cotlet.dev, so the agent can follow up no-shows, find clients to block after repeated no-shows, fill slots from the waitlist, add up staff sales for payday, list open gift vouchers and win back lapsed clients in your own signed-in Ovatu account.
---

# Ovatu through Cotlet.dev

## What it does

Cotlet.dev runs your own Chrome in the cloud. The agent works in Ovatu (ovatu.com) there, signed in as you.

## Setup

1. Get an API key at https://cotlet.dev/app.
2. Add the MCP server `https://cotlet.dev/mcp/v1` with header `Authorization: Bearer <your key>`.

## Working rules

- First call `cotlet_app_guide` with app "ovatu".
- Then use `cotlet_browser_open`, `cotlet_browser_read` and `cotlet_browser_click`, one call at a time. Wait for each answer.
- At a sign-in page or CAPTCHA, stop and give the user the browser link.
- Ask the user before sending, publishing, deleting or paying.
- Close the browser with `cotlet_browser_close` when done.

More: https://cotlet.dev/integrations/mcp/ovatu?utm_source=clawhub&utm_medium=skill&utm_campaign=ovatu
