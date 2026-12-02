# SofiaStage Events extension for Gemini CLI

Connects [Gemini CLI](https://geminicli.com/) to the public, read-only
[SofiaStage](https://sofiastage.com/) MCP server, so you can ask about current theatre, music, dance and
children's events in Sofia and other Bulgarian cities.

## Install

```bash
gemini extensions install https://github.com/lordcris/sofiastage-events
```

No account, sign-in or API key is needed.

## Example prompts

- What theatre performances are on in Sofia this Saturday evening after 19:00?
- When and where does Boyan Arsov perform next?
- Are there any children's shows in Plovdiv in the next two weeks?

## What it provides

The extension adds one remote MCP server, `https://api.sofiastage.com/mcp` (Streamable HTTP), with five
read-only tools: `search_events`, `get_event`, `search_catalog`, `get_performer` and `get_editorial`.
Ticket and event links are informational; the server never books tickets or takes payment.

- Documentation: https://api.sofiastage.com/docs
- Support: https://api.sofiastage.com/support
- Privacy: https://api.sofiastage.com/privacy
- Terms: https://api.sofiastage.com/terms

The same server is listed in the official MCP Registry as `com.sofiastage/events`.
