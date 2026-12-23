# Claude Imagine — MCP Server & Claude Code Plugin
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lumian2015-claudeimagine-mcp-d2544f26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lumian2015-claudeimagine-mcp-d2544f26)


English | [한국어 (클로드 이미지 생성 MCP)](./README.ko.md) | [日本語 (Claude 画像生成 MCP)](./README.ja.md) | [Español (Generador de imágenes para Claude)](./README.es.md) | [Português (Claude Gerar Imagens)](./README.pt.md)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that
gives Claude the ability to generate images and videos — something it can't
do natively. Connect once, then ask Claude for an image or video in plain
language.

This is an **independent, unofficial** server built on top of the
[Claude Imagine](https://claudeimagine.com) API. It is not affiliated with,
sponsored by, or endorsed by Anthropic.

This repository documents the connector and its manifest (`server.json`, as
published to the [official MCP
Registry](https://registry.modelcontextprotocol.io)). The server itself runs
as part of the Claude Imagine web app, whose source is closed. It is unrelated
to other open-source projects that also use the name "claude-imagine".

## Endpoint

```
https://claudeimagine.com/api/mcp
```

Transport is Streamable HTTP. Auth is OAuth 2.1 with PKCE and dynamic client
registration — there's no API key to paste. Your Claude client discovers the
auth endpoints automatically and opens a browser window to log in and
consent.

New accounts start with 9 free credits. The first authenticated MCP
connection unlocks a one-time 6-credit bonus (valid 14 days), for up to 15
free credits total before you need to pay anything.

## Setup

**Claude Code — as a plugin (recommended):**

```bash
/plugin marketplace add lumian2015/claudeimagine-mcp
/plugin install claude-imagine@claudeimagine-mcp
```

The plugin ships nothing but this server's configuration, so installing it is
the same as adding the connector by hand — it just keeps the setup versioned
and lets `/plugin` manage updates. Claude Code reports the server as
`needs-auth` until you run `/mcp` and complete the browser login once.

**Claude Code — as a plain connector:**

```bash
claude mcp add --transport http claude-imagine https://claudeimagine.com/api/mcp
```

**claude.ai / Claude Desktop:** add it as a custom connector — Customize →
Connectors → **+** → Add custom connector → paste the URL above. Full
walkthrough (including Team/Enterprise setup): [claudeimagine.com/claude-image-mcp](https://claudeimagine.com/claude-image-mcp).

## Tools (11 MCP Tools)

| Tool | What it does |
| --- | --- |
| `generate_image` | Image from a text prompt. `model`: `nano-banana-2` (default), `nano-banana-2.1`, `gpt-image-2.6` (with `quality` and `gif` output), `gpt-image-2.5`, `seedream-5.5`, `flux-3-image`, `flux-3-klein`, `z-image`. Optional `aspect_ratio` and `resolution` (`1k`/`2k`/`4k`). |
| `edit_image` | Change an existing image from one or more reference URLs with the same model and size options. |
| `vectorize_image` | Trace a generated still or public PNG/JPG/WebP into an editable SVG vector file (2 credits). |
| `list_styles` | Named looks for `generate_image`: YouTube thumbnails, book covers, album and podcast art, posters, blog covers and product photos, four styles each. Free; pass the chosen id as `style`. |
| `generate_video` | Video from a prompt, starting image, or reference clip. `model`: `h3-max-turbo` (first 5 s / 480p clip free for eligible accounts), `grok-imagine`, `seedance-2.5`, `seedance-2.0`, `seedance-2.0-fast`, `seedance-2.0-mini`, `gemini-omni-1.2-flash`, `veo-3.1-fast`, `kling-4.0`, `kling-4.0-flash`, `kling-2.5-turbo`. |
| `plan_product_ad` | Guided product-ad workflow with budget safeguards. |
| `quote_generation` | Exact credit cost of a call **before** you make it, with your balance and plan eligibility. Free; nothing is reserved. |
| `check_generation` | Collect the result of a generation that outlived its original request. |
| `list_generations` | Your recent generations across web and MCP. |
| `list_models` | Available image and video models with the live credit cost for your plan tier. |
| `get_credits` | Your remaining credit balance. |

Credits are consumed on a successful generation and refunded automatically
if one fails. Full tool reference, per-model duration/resolution tables, and
pricing: [claudeimagine.com/docs/mcp](https://claudeimagine.com/docs/mcp).

## Skill or MCP?

Claude Imagine also ships a [Claude Code
Skill](https://github.com/lumian2015/nano-banana-claude-skill) that calls the
same API with a plain API key instead of OAuth — useful when you want a
single generation written straight into a repo from Claude Code specifically.
The MCP server works everywhere: Claude Code, claude.ai, and Claude Desktop,
sharing one credit balance with the Skill and the web app.

## Localized Guides

- **English**: [Claude Image Generation](https://claudeimagine.com/) · [Claude Image MCP Setup](https://claudeimagine.com/claude-image-mcp)
- **한국어**: [클로드 이미지 생성](https://claudeimagine.com/ko) · [클로드 이미지 생성 MCP 설정 가이드](https://claudeimagine.com/ko/claude-image-mcp)
- **日本語**: [Claude 画像生成](https://claudeimagine.com/ja) · [Claude Code 画像生成ガイド](https://claudeimagine.com/ja/claude-code-image-generation)
- **Español**: [Generador de imágenes para Claude](https://claudeimagine.com/es) · [¿Claude puede generar imágenes?](https://claudeimagine.com/es/can-claude-generate-images)
- **Português**: [Claude Gerar Imagens](https://claudeimagine.com/pt) · [O Claude faz imagens?](https://claudeimagine.com/pt/can-claude-generate-images)
- **Français**: [Claude peut-il générer des images ?](https://claudeimagine.com/fr/can-claude-generate-images)

## License

MIT — see [LICENSE](LICENSE). This covers the documentation and manifest in
this repository; it does not grant rights to the Claude Imagine service
itself.
