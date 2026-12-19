<p align="center">
  <a href="https://syro.ai">
    <img src="./banner.png" alt="Syro — Run your business with AI agents safely on Draft Branches" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://syro.ai"><img src="https://img.shields.io/badge/Website-syro.ai-1d4ed8" alt="Website" /></a>
  <a href="https://syro.ai/mcp"><img src="https://img.shields.io/badge/MCP_Docs-syro.ai%2Fmcp-2563eb" alt="MCP Docs" /></a>
  <a href="https://www.npmjs.com/package/@syroai/syro-mcp-server"><img src="https://img.shields.io/npm/v/@syroai/syro-mcp-server?color=0f172a&label=npm" alt="npm" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.syro%2Fsyro-mcp-server/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-ai.syro%2Fsyro--mcp--server-0f172a" alt="Official MCP Registry" /></a>
  <a href="https://x.com/syroai_"><img src="https://img.shields.io/badge/X-@syroai__-000000" alt="X @syroai_" /></a>
</p>

## About Syro

**[Syro](https://syro.ai)** is an AI-native business platform for creators, consultants, and digital brands — combining custom-domain storefronts, digital & physical product checkout, Calendar Bookings (Pro+), direct Stripe payouts, and **Model Context Protocol (MCP)** integration so AI agents can inspect and draft changes safely without touching live production.

## Connect Your AI Agent

Connect **ChatGPT, Claude, Claude Code, Codex, Cursor, VS Code, Cline, Kilo**, or any MCP client to your Syro workspace:

- **Hosted Remote MCP (OAuth 2.1 + S256 PKCE):** `https://api.syro.ai/api/v1/mcp`
- **Local Stdio Package (Node.js ≥ 20, zero runtime dependencies):** `npx -y @syroai/syro-mcp-server`

```bash
# Claude Code quick connect
claude mcp add --transport http syro https://api.syro.ai/api/v1/mcp
```

## Public Repositories

| Repository | Description | Package / Registry |
|---|---|---|
| [**`syro-ai/syro-mcp-server`**](https://github.com/syro-ai/syro-mcp-server) | Official Syro MCP server (zero-dependency local stdio bridge + hosted OAuth 2.1 docs) | [`@syroai/syro-mcp-server`](https://www.npmjs.com/package/@syroai/syro-mcp-server) · `ai.syro/syro-mcp-server` |

## Security & Owner-Control Architecture

- **Draft-Branch isolation:** Storefront and catalog edits land on a staged Draft Branch so the business owner reviews diffs before deploying to live Main.
- **Strict scope enforcement:** Read-only OAuth tokens and API keys reject write requests with `scope_not_granted`.
- **Owner-only critical actions:** Live production deploy, payouts, API key management, team invites, and billing changes have no MCP tool (`human_only`).
- **Single-Space scoping:** Every OAuth grant and API key is strictly bound to one Syro Space.

## Links

[Website](https://syro.ai) · [MCP Guide](https://syro.ai/mcp) · [Pricing](https://syro.ai/pricing) · [Support](https://syro.ai/support) · [Privacy](https://syro.ai/privacy) · [Terms](https://syro.ai/terms) · `support@syro.ai`
