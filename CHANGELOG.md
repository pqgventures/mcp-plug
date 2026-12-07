# Changelog

Dates are when the registry was checked. Versions follow semver: minor for new clients or install methods, patch for corrections.

## 0.3.0 — 2026-12-07

Monthly review: all 35 clients re-read, 4 new.

- New clients: Antigravity (`agy mcp add` or `~/.gemini/config/mcp_config.json`), Factory Droid (`droid mcp add` or `~/.factory/mcp.json`), Grok (remote connectors at grok.com/connectors) and Grok Build CLI (`grok mcp add` or `~/.grok/config.toml`).
- VS Code: the config method now writes the Copilot Global file `~/.copilot/mcp-config.json` with `mcpServers` (Copilot harness, default since 1.143). The `servers` format in `.vscode/mcp.json` belongs to the Local harness, removed in February 2027. Deeplink and `code --add-mcp` unchanged.
- Kiro: new one-click link `kiro://kiro.mcp/add?name=…&config=…` (web fallback `kiro.dev/launch/mcp/add`); the config file is now secondary. CIMD supported.
- JetBrains: new method for Air (bundled from 2026.3), `~/.jetbrains/mcp/mcp.json`. Junie supports CIMD, then DCR.
- BoltAI: remote servers, OAuth and headers; new primary Connectors method; config moved to `~/.boltai/mcp.json`.
- Perplexity: local servers are gone; remote-only flow under Plugins → Add custom → Add MCP connector. `openUrl` is `perplexity.ai/computer/plugins`.
- Claude (web and desktop): up to 4 fixed request headers on every plan, so the add-link and steps methods now also show for servers with headers. ChatGPT: CIMD preferred, Pro read/fetch only, final button is **Create as a plugin**.
- Continue: headers via `requestOptions.headers`. Copilot CLI and Augment: OAuth (DCR; CIMD on Copilot CLI). Msty: 3.x docs, CIMD.
- Renames and status: Cursor docs now live under Grok Build (`cursor://` link and `~/.cursor/` unchanged), Windsurf is Windsurf (Devin Desktop), Le Chat is Work. Roo Code was shut down on 2026-05-15 (repo archived); Amazon Q Developer ends support on 2027-04-30.
- Smaller: Manus (Create → Add MCP by URL), Copilot Studio (Copilot harness step, per-turn server cap), Zed and Cline paths, Claude Code limits, Amazon Q `default.json`, Visual Studio re-trust on change (18.7), Gemini app needs DCR.
- Sources: broken Visual Studio GitHub doc replaced by the release notes; opencode docs moved to `anomalyco/opencode`; Codex docs moved to learn.chatgpt.com.
- research/ECOSYSTEM.md: no spec release after 2026-07-28; next planned 2027-03-30 (six-month cycle). Draft: CIMD points to draft -03, `_meta` back on sampling, elicitation and roots.

## 0.2.1 — 2026-11-10

- Claude (web and desktop): the add-connector link is now `https://claude.ai/new?modal=add-custom-connector&connectorName=…&connectorUrl=…#customize/connectors`, and `openUrl` is `https://claude.ai/new?modal=add-custom-connector#customize/connectors`. Replaces `claude.ai/customize/connectors?modal=…` and `claude.ai/settings/connectors`.

## 0.2.0 — 2026-11-08

Widget options asked for by the first product to embed it (Fluxo, an Open Finance app for regular people).

- `audience="consumer"`: one button and one short line; manual steps, server URL, plans and docs go under a closed "Didn't open? Do it by hand"; developer tips (limits) are hidden. New registry fields `oneClick` and `short` on install methods.
- `primary="claude-ai,chatgpt"`: only those apps get tabs; the rest sit behind an "Others" tab with sub-chips.
- `button-style="outline"` and new parts `button-primary`, `button-secondary`, `dot`, `manual`, `subtabs`, `subtab`.
- `dots="none"` hides the colour dots.
- Single-line commands and URLs keep the Copy button inside the box; multi-line snippets keep it in a header row.

## 0.1.0 — 2026-11-08

First release.

- Registry of 32 clients, each checked against official docs on 2026-11-08: Claude, ChatGPT, Claude Code, Codex, Cursor, VS Code, Claude Desktop, Gemini CLI, Windsurf, Gemini, Le Chat, Perplexity, Copilot Studio, Notion AI, Poke, Manus, Goose, LM Studio, Zed, Cline, Roo Code, Kilo Code, OpenCode, JetBrains AI, Visual Studio, Kiro, Warp, Raycast, Msty Studio, BoltAI, Amazon Q Developer and Instinct.
- `<mcp-plug>` web component (no dependencies, en and pt-BR, themes, events), README badges with an app-link redirector on GitHub Pages, CLI, demo page.
- Tests for the exact link encodings (Cursor, VS Code, LM Studio, Goose, Claude), CLI commands, and a sweep of every client × server type × language. Weekly link check in CI.
- Findings worth knowing: ChatGPT moved custom MCP servers to **Plugins** (chatgpt.com/plugins); Windsurf's agent now uses Devin's config (`~/.config/devin/mcp_config.json`); MCP spec 2026-07-28 deprecates DCR in favour of CIMD; Instinct has no way to add tools yet.

