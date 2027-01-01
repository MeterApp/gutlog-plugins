---
name: gutlog-setup
description: Check or repair the plugin's connection to Gutlog — sign in through the browser, sign in again after it expires, and see which organization the connection uses. Use for "connect Gutlog", "sign in to Gutlog", "the Gutlog tools are missing", "am I connected to Gutlog"; do not use for logging food or reading the diary once connected (gutlog) or for plans and billing (gutlog-billing).
---

# Connect to Gutlog

The plugin has one connection: the hosted Gutlog server, which the host app
signs in to through the browser. There is nothing to install and no key to
enter.

1. **Sign in.** The first tool call opens the Gutlog sign-in in the browser.
   In Claude Code, `/mcp` shows the connection and signs in again if needed.
   Codex, Cursor and the Claude and ChatGPT apps sign in from their connector
   settings. The person signs in themselves.
2. **Check it.** `get_organization` returns the organization and the caller's
   role. `get_onboarding` says what to set up next.
3. **If tools are missing,** the sign-in has expired or was declined: have the
   person sign in again from the same place, then retry.

To use Gutlog in another app or on their phone, the person opens
https://getgutlog.com/setup?ref=setup-plugin and picks the app. For scripts, CI
or a backend, they follow the
[Gutlog docs](https://getgutlog.com/docs?ref=setup-plugin) themselves. The
plugin does not use API keys: never ask for one or accept one in this
conversation.
