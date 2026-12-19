# OneLence AI plugins

Plugins that bring [OneLence](https://onelence.com), the growth operating system for founders and marketing teams, into AI agents. Ask what deserves attention across ads, SEO, AI search and affiliate partners, and what to scale, hold or stop with the evidence behind each call. Coding agents can also install and verify OneLence tracking.

| Plugin | Clients | What it adds |
|---|---|---|
| [`onelence`](plugins/onelence) | Claude Code and Cowork, Cursor, Codex, Antigravity | The OneLence remote MCP server (`https://mcp.onelence.com`, OAuth sign-in) and six skills: get started, daily brief, weekly review, decision review, record a change, install tracking |

## Install

**Claude Code**

```
/plugin marketplace add Crelora/onelence-ai-plugins
/plugin install onelence@onelence
```

**Cursor and Codex**: install OneLence from each client's plugin marketplace. This repository carries the manifests both use:
- Cursor: `.cursor-plugin/`
- Codex: `.codex-plugin/` and `.agents/plugins/marketplace.json`

**Antigravity**: install OneLence from the Antigravity Marketplace, or install the `plugins/onelence` folder of this repository as a local plugin. Antigravity reads `.antigravity-plugin/plugin.json` and `mcp_config.json`.

**Any MCP client**: add the remote server `https://mcp.onelence.com` and sign in when prompted. Clients that only start local servers can use the [onelence CLI](https://www.npmjs.com/package/onelence) as a local bridge; its npm page explains how to install and run it.

## Layout

```
.claude-plugin/marketplace.json     Claude Code marketplace
.cursor-plugin/marketplace.json     Cursor marketplace
.agents/plugins/marketplace.json    Codex marketplace
plugins/onelence/
  .claude-plugin/plugin.json        Claude manifest
  .cursor-plugin/plugin.json        Cursor manifest
  .codex-plugin/plugin.json         Codex manifest
  .antigravity-plugin/plugin.json   Antigravity manifest
  .mcp.json                         Remote MCP server for Claude, Cursor and Codex
  mcp_config.json                   The same server in Antigravity's format
  skills/<name>/SKILL.md            Agent skills, shared by every client
  assets/logo.png                   512 px logo
  assets/logo-antigravity.png       512 px logo with the 10% margin Antigravity asks for
```

## Privacy and support

The plugins run no local code. Tool calls go to `https://mcp.onelence.com` over HTTPS with an OAuth token the user grants for one workspace.

- [Privacy policy](https://onelence.com/privacy-policy)
- [Terms](https://onelence.com/terms-of-service)
- [Support](https://onelence.com/contact)

## License

MIT
