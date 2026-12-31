# Installing the ConveyThis MCP server (for AI agents such as Cline)

> Claude (web, desktop and phone) and ChatGPT users do not need a key. Follow the "Claude and ChatGPT: press Connect" section of the [README](README.md) instead. The steps below are for developer tools.

This is a hosted (remote) MCP server. Do not clone, build or run anything locally.

## 1. Ask the user for an API key

The user creates a key in their ConveyThis dashboard: https://app.conveythis.com/mcp-keys/
(menu "MCP / AI Agents"). The key starts with `ct_mcp_`. It is read-only unless the user
ticked a write scope. Never print the key back in chat or commit it to a repository.

If the user has no ConveyThis account, they can create a free one at https://www.conveythis.com

## 2. Add the server to the MCP settings

Cline: open `cline_mcp_settings.json` (MCP Servers > Configure). In current Cline versions it is at
`~/.cline/data/settings/cline_mcp_settings.json` (Windows: `C:\Users\<user>\.cline\data\settings\cline_mcp_settings.json`).
Edit that file directly; no git, npm or local build is needed. Add:

```json
{
  "mcpServers": {
    "conveythis": {
      "type": "streamableHttp",
      "url": "https://mcp.conveythis.com/mcp",
      "headers": { "Authorization": "Bearer ct_mcp_YOUR_KEY" },
      "disabled": false
    }
  }
}
```

Replace `ct_mcp_YOUR_KEY` with the user's key.

## 3. Check the connection

Call the read-only tool `list_projects` (or `get_translation_stats`), for example ask:
"How far along is my Spanish translation?" A 401 error means the key is wrong or revoked.
