# Launchator for Claude Code
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-launchator-claude-plugin-1d12be01/badge.svg)](https://www.tensorblock.co/mcp/servers/github-launchator-claude-plugin-1d12be01)


Launch your product on [Launchator](https://launchator.com) from your coding agent, and search Launchator's directory of new SaaS, AI and indie products, MCP servers, Claude skills and AI agents.

This repo contains:

- **A Claude Code plugin** (`plugins/launchator`) that connects Launchator's remote MCP server and adds the `launchator` skill.
- **The `launchator` skill** (`plugins/launchator/skills/launchator/SKILL.md`), usable on its own in any agent that supports skills.

## What it does

- **Launch**: draft your listing from your homepage, edit it, add the "Featured on Launchator" link to your footer, deploy, verify the link and publish. Free listings need a normal followed link back to launchator.com on your homepage.
- **AI-ready check**: once you're live, score how well ChatGPT, Claude and Perplexity can read and recommend your site, with fixes your agent can apply.
- **Search**: find products by what they do, look up a listing, or find alternatives. No account needed.

## Install

### Claude Code plugin

```bash
claude plugin marketplace add launchator/claude-plugin
```

```bash
claude plugin install launchator@launchator
```

When you enable it, Claude Code asks for an optional **Launchator access token**. Create one at [launchator.com/agents](https://launchator.com/agents) to launch your own product. Leave it empty to only search.

Then, in your product's project, ask Claude:

> Launch this project on Launchator.

### MCP server only

```bash
claude mcp add --transport http launchator https://launchator.com/api/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

Cursor, Codex, VS Code and other MCP clients: see [launchator.com/agents](https://launchator.com/agents). Searching works without a token in any client that supports remote MCP servers, including Claude and ChatGPT custom connectors (URL `https://launchator.com/api/mcp`).

## Tools

| Tool | Token | What it does |
|---|---|---|
| `search_products` | No | Search listings by what they do |
| `get_product` | No | One listing's details |
| `alternatives_to` | No | Similar products |
| `list_categories` | No | Categories with product counts |
| `submit_product` | Yes | Draft a listing from a homepage URL |
| `list_my_products`, `get_my_product` | Yes | Your listings, their status and next step |
| `update_listing` | Yes | Edit the listing text |
| `get_badge_snippet` | Yes | The link your homepage needs |
| `verify_backlink` | Yes | Check the live homepage and publish |
| `publish` | Yes | Re-check after confirming your email |
| `check_ai_ready` | Yes | AI-ready check of your live site (3 times a day) |

## Privacy and security

Tokens only act on your own listings and can be revoked at [launchator.com/agents](https://launchator.com/agents). Keep your token in the plugin setting or your MCP client's config, never in a committed file. See the [privacy policy](https://launchator.com/privacy) and [terms](https://launchator.com/terms).

Questions: contact@launchator.com

## MCP Registry

`mcp-registry/server.json` is Launchator's entry in the [official MCP Registry](https://registry.modelcontextprotocol.io) (`com.launchator/launchator`).
