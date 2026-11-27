# Videxu for AI agents

Videxu turns your website or your ideas into short, on-brand, viral explainer videos with voiceover and captions for Reels, TikTok, Shorts and ads, made for you and ready to post.

This repository connects AI agents to Videxu. It holds the Videxu remote MCP server configuration (`https://api.videxu.com/mcp`) and a skill that teaches the agent how to:
- check current prices and create a checkout link (the person always pays);
- see how many videos are left;
- start a video for a website;
- follow it and download it.

It works with Claude Code, Codex, Gemini CLI, OpenClaw, Hermes Agent and other clients that read Agent Skills or MCP configuration.

## What you need

- A Videxu account with videos left to make videos (buy at https://videxu.com). Prices and checkout links work without an account.
- **Sign-in:** OAuth 2.1 with dynamic client registration. Clients that support it ask you to sign in to Videxu and allow access.
- **Or an API key** from https://app.videxu.com, under "API, MCP & CLI", in the environment variable `VIDEXU_API_KEY`. Keys are read-only unless you tick "Can make videos".

Each new video uses one of the account's videos left, with at most 10 new videos per account every 24 hours.

## Install

**Claude Code**

```bash
claude plugin marketplace add videxu/videxu-explainer-video-mcp
claude plugin install videxu@videxu
```

Then run `/mcp` in Claude Code and sign in to Videxu.

**Gemini CLI**

```bash
gemini extensions install https://github.com/videxu/videxu-explainer-video-mcp
```

Gemini CLI opens the Videxu sign-in when the server first asks for it.

**Codex**

```bash
codex mcp add videxu --url https://api.videxu.com/mcp
codex mcp login videxu
```

Then copy `skills/videxu` into your skills folder.

**OpenClaw / Hermes Agent / other Agent Skills clients:** install the skill from `skills/videxu`. Add the MCP server `https://api.videxu.com/mcp` (Streamable HTTP), with OAuth or the header `Authorization: Bearer $VIDEXU_API_KEY`.

## Files

| File | For |
| --- | --- |
| `skills/videxu/SKILL.md` | The skill (Agent Skills format) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `plugin.json`, `mcp.json` | Agent Plugins (Codex, ChatGPT desktop) |
| `gemini-extension.json` | Gemini CLI |

## Links

- Developer docs: https://videxu.com/auth.md
- Support: support@videxu.com
- Privacy: https://videxu.com/privacy-policy
- Terms: https://videxu.com/terms-of-service
- Refunds: https://videxu.com/refund-policy

Videxu is operated by Strejaru Mihai PFA. MIT licensed (this repository's files only; the Videxu service has its own terms).
