# VarynForge MCP server

VarynForge closed its SEO product in December 2026, and its research, brief, content plan and radar tools are removed from this server. The server still answers at the same address, and new tools will be added to it when they are ready.

What changed: [varynforge.com/docs](https://www.varynforge.com/docs?utm_source=github_mcp_repo&utm_medium=readme)

---

## Endpoint

```
https://app.varynforge.com/api/mcp
```

Streamable HTTP transport. OAuth 2.1 with dynamic client registration. On first tool call from your host, a browser window opens to sign in once.

## 60-second install

### Claude Desktop

Built-in Connectors UI — no config file needed.

1. Open Claude Desktop → **Settings → Connectors**
2. Click **Add custom connector**
3. Paste the URL: `https://app.varynforge.com/api/mcp`

<details>
<summary>Or paste this into <code>claude_desktop_config.json</code></summary>

```json
{
  "mcpServers": {
    "varynforge": {
      "url": "https://app.varynforge.com/api/mcp"
    }
  }
}
```

</details>

### Claude Code

```bash
claude mcp add --transport http varynforge https://app.varynforge.com/api/mcp
```

### Codex (CLI + IDE extension)

```bash
codex mcp add varynforge --url https://app.varynforge.com/api/mcp
```

If this is the first MCP server in Codex, you may need to enable the `experimental_use_rmcp_client` flag in `~/.codex/config.toml`.

### Cursor

One-click install — open this URL in Cursor:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=varynforge&config=eyJ1cmwiOiJodHRwczovL2FwcC52YXJ5bmZvcmdlLmNvbS9hcGkvbWNwIn0=
```

<details>
<summary>Or paste this into <code>.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "varynforge": {
      "url": "https://app.varynforge.com/api/mcp"
    }
  }
}
```

</details>

### VS Code

One-click install:

```
https://insiders.vscode.dev/redirect/mcp/install?name=varynforge&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.varynforge.com%2Fapi%2Fmcp%22%7D
```

## Tools

- `get_instructions`: what VarynForge is today and what this server offers.
- `get_account_status`: the account you are signed in to, one of its organizations, and that organization's plan.
- `list_organizations`: your organizations, your role in each, and pending invitations.
- `send_feedback`: a note to the VarynForge team.

A call to a removed tool returns a message that says so. It starts nothing and charges nothing.

## Registry / catalog presence

- **Official MCP Registry**: [`com.varynforge/server`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.varynforge/server)
- **Glama**: [glama.ai/mcp/connectors/com.varynforge/server](https://glama.ai/mcp/connectors/com.varynforge/server)

## Repository scope

This repo is intentionally documentation-only — a public landing surface for catalog moderators and host operators. The MCP server itself is a hosted service at the endpoint above; the implementation lives in the (closed-source) `varyn-forge` application.

## Support + feedback

- Open an issue on this repo for catalog metadata corrections or install guide bugs.
- Account, billing or stored data: `support@varynforge.com`.

---

© VarynForge. Hosted MCP server is proprietary; this documentation repo is freely linkable and quotable.
