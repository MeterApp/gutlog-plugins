# Gutlog plugin

The [Gutlog](https://getgutlog.com?ref=plugin) plugin for Claude Code, Codex, Cursor and other
agents, by Meter: the hosted Gutlog MCP server and ten skills.

| skill | for |
| --- | --- |
| `gutlog` | what Gutlog is, today's diary, the setup checklist, and which skill to use |
| `log-food` | log meals from a photo, a sentence, a barcode or a label; fix them after |
| `review-diary` | summaries against goals, what you eat most, the diary audit, exports |
| `gut-check` | symptom check-ins and patterns (hypotheses, never diagnoses) |
| `elimination-diet` | low-FODMAP and single-food tests, safety screen first |
| `clean-check` | clean-ingredient verdicts with evidence levels, organic advice, swaps |
| `gutlog-setup` | sign in and check the connection |
| `gutlog-billing` | plans, daily analyses, upgrades |
| `pantry` | the kitchen inventory: what is on hand and where, what expires, the shopping list |
| `recipes` | your own recipes: saved, versioned, rated, compared, shared by link |

Install in Claude Code:

```
/plugin marketplace add MeterApp/gutlog-plugins
/plugin install gutlog@gutlog
```

Install the plugin, then use any tool: your agent opens a Gutlog sign-in in the browser and
keeps the connection. In Claude Code, `/mcp` shows the connection and signs in again if needed.
Codex, Cursor and the Claude and ChatGPT apps sign in the same way from their connector
settings. The plugin uses no API key.

To connect another app, see https://getgutlog.com/setup?ref=plugin. Building on Gutlog from code?
See the [developer docs](https://getgutlog.com/docs?ref=plugin). This directory is published from
the Gutlog source repository; open issues at https://getgutlog.com/feedback?ref=plugin.

## What it sends and fetches

The plugin is instructions plus one remote connection. It has no scripts, hooks or local server
and installs nothing. Your host app keeps the sign-in.

- Your host app signs you in through the browser and sends its own sign-in token and each tool
  call's input to `https://getgutlog.com/api/mcp` over HTTPS. The plugin connects to nothing else.
- Meals, symptoms, programs, the pantry and recipes you ask it to save are stored in your Gutlog
  account. Food and symptom data is never sent to ad or analytics services.
- Your assistant reads a meal photo itself and sends Gutlog the list of foods. If you ask Gutlog's
  own model to read a photo or text instead, Gutlog sends it to its AI provider, Anthropic.
- A barcode Gutlog does not know is looked up in Open Food Facts.
- Paying needs your approval. Checkout links open Stripe.

Privacy: [Privacy policy](https://getgutlog.com/privacy?ref=plugin) · Terms: [Terms of service](https://getgutlog.com/terms?ref=plugin) · Support: [Docs](https://getgutlog.com/docs?ref=plugin)
