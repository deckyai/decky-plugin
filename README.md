# Decky AI for Claude

Decky AI creates finished, editable PowerPoint decks. Claude reads your files and writes the brief.
Decky designs every slide on your company master, draws native charts from your figures and returns
a .pptx you open and keep editing in PowerPoint.

The plugin adds the Decky connector (`https://mcp.decky-ai.com/mcp/`) and a skill that takes Claude
from the brief to the finished deck.

## Requirements

A Decky AI account. You sign in the first time Claude uses Decky, and a free account is created if
you don't have one. Credits and plans are explained at
[docs.decky-ai.com/credits-and-plans](https://docs.decky-ai.com/credits-and-plans).

Work accounts with Decky Enterprise connect `https://mcp.decky-ai.com/enterprise/mcp` instead, see
[Work accounts](https://docs.decky-ai.com/authentication#work-accounts-decky-enterprise).

## Install

In Claude: Customize, then Plugins, then Decky AI.

In Claude Code:

```
/plugin marketplace add deckyai/decky-plugin
/plugin install decky@decky
```

## What to ask for

- "Turn this report into a 10-slide board deck on our company master."
- "Make a 5-slide client update from these meeting notes."
- "Build a seed pitch deck from this one-pager and our financial model."

## Data

The brief and the material Claude passes to Decky are sent to Decky AI, which builds the deck and
keeps the file for 30 days. See the [privacy policy](https://www.decky-ai.com/privacy-policy) and
[terms](https://www.decky-ai.com/terms-conditions). Documentation:
[docs.decky-ai.com](https://docs.decky-ai.com). Support: hello@decky-ai.com.
