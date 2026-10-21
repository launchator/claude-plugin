# Launchator plugin

Launch your product on [Launchator](https://launchator.com), a free launch directory for SaaS, AI and indie products, MCP servers and agent skills, without leaving your coding agent. You can also search the directory, and run a free check of how well AI assistants can read your site.

## What it does

- **Search** Launchator's listings by what a product does, look up one listing, or find alternatives. No account needed.
- **Launch your product:**
  - draft the listing from your homepage, and review and edit it with you;
  - add the "Featured on Launchator" link to your site's footer, then deploy;
  - verify the link on your live homepage and publish the listing.
  - Free listings need a normal followed link to launchator.com on your homepage.
- **AI-ready check:** once you're live, score how well ChatGPT, Claude and Perplexity can read your site, with fixes Claude can apply in your codebase.

The plugin contains one skill (`launchator`) and connects one remote MCP server. It runs no local code, hooks or scripts.

## Setup

When you enable the plugin, Claude asks for an optional **Launchator access token**. Create one at [launchator.com/agents](https://launchator.com/agents) (a confirmed email is required) if you want to launch your own product. Leave it empty to only search. The token is stored in your system's secure credential store and only acts on your own listings; you can revoke it on the same page.

Then, in your product's project, ask: "Launch this project on Launchator."

## Data and network

The plugin only talks to Launchator's MCP server at `https://launchator.com/api/mcp`. It sends:
- your search queries;
- for launches, your product's homepage URL, the listing text you approve, and your access token (as an `Authorization: Bearer` header).

Launchator's server then loads your public homepage to draft the listing, check the backlink and run the AI-ready check, and uses Anthropic's Claude API to draft listing text. Listings you publish are public on launchator.com. Edits to your own codebase (the footer link, AI-ready fixes) are made by Claude in your session, and the skill tells Claude to show you the changes before deploying.

See the [privacy policy](https://launchator.com/privacy) and [terms](https://launchator.com/terms). Support: contact@launchator.com.
