<p align="center">
  <a href="https://www.conveythis.com/mcp"><img src="assets/conveythis-logo.png" alt="ConveyThis" width="96" height="96" /></a>
</p>

<h1 align="center">ConveyThis MCP server</h1>

<p align="center">
  Let Claude, ChatGPT or your own AI agent read and manage your <a href="https://www.conveythis.com">ConveyThis</a> website translations.<br />
  Works with Claude, ChatGPT, Claude Code, Cursor, VS Code, Cline, Codex and any MCP client that supports Streamable HTTP.
</p>

<p align="center">
  <a href="https://www.conveythis.com/mcp">Overview</a> &nbsp;|&nbsp;
  <a href="https://www.conveythis.com/mcp/connect">Setup guide</a> &nbsp;|&nbsp;
  <a href="https://app.conveythis.com/mcp-keys/">Create an API key</a>
</p>

---

This is a **hosted** MCP server. There is nothing to install or run: point your client at the endpoint
below and sign in with **Connect** (Claude and ChatGPT) or authenticate with your own API key.

| | |
|---|---|
| Endpoint | `https://mcp.conveythis.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | **"Connect" sign-in (OAuth)** for Claude and ChatGPT, or `Authorization: Bearer ct_mcp_…` |
| Registry name | `com.conveythis/mcp` ([MCP Registry](https://registry.modelcontextprotocol.io)) |

## What you can ask

Once connected, ask in plain language:

- "How far along is my Spanish translation?"
- "What is our approved German term for *dashboard*?"
- "Find every French translation that still says *free trial*."
- "Which pages are excluded from translation on my store?"
- "How many words have I used on my plan this month?"

## Claude and ChatGPT: press Connect

Claude and ChatGPT sign in with your ConveyThis account. You do not need an API key for them.

**Claude (web, desktop or phone)**

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), click **+**, then **Add custom connector**.
2. Paste `https://mcp.conveythis.com/mcp` as the address and name it `ConveyThis`. Click **Add**.
3. Click **Connect**. Sign in to your ConveyThis dashboard, choose what the app may do, and click **Approve**.

Claude Team and Enterprise: an owner adds the connector first under Organization settings, Connectors, Add, Custom, Web.
Then each member connects their own ConveyThis account. The free Claude plan allows one custom connector.
Once it is added on the web, the connector is also there in Claude Desktop and the Claude phone apps.

**ChatGPT**

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), click the plus button, then **Add custom MCP server**.
2. Name it `ConveyThis`, paste `https://mcp.conveythis.com/mcp` as the Server URL, and choose **OAuth**. If ChatGPT asks how it identifies itself, choose **CIMD**. Click **Create as a plugin**.
3. Sign in to ConveyThis, choose what the app may do, and click **Approve**.
4. In a chat, type @ and choose ConveyThis. Menu names in ChatGPT can differ by plan, and a workspace admin may need to allow custom servers.

**What the approval page asks**

The app can always read your websites, statistics, translations, glossary, rules and plan status.
Three boxes stay off unless you tick them:

- **Edit translations**
- **Edit the glossary** (matching translations are translated again)
- **Edit exclusion rules and the page whitelist**

No app can add or remove a website, change your plan or touch billing.

**Disconnect, or change what an app may do**

- Go to [app.conveythis.com/mcp-keys](https://app.conveythis.com/mcp-keys/), open **Connected apps**, and click **Disconnect**. It stops within a minute.
- To change what an app may do, disconnect it, then connect again and tick other boxes.
- A connection ends by itself after 90 days without use.

Steps 1 and 2 below (the API key) are for developer tools such as Claude Code, Cursor and Codex. Claude and ChatGPT users can skip them.

## 1. Create an API key

*For developer tools only (see the section above for Claude and ChatGPT).*

Open your ConveyThis dashboard, go to **MCP / AI Agents** ([app.conveythis.com/mcp-keys](https://app.conveythis.com/mcp-keys/))
and create a key. It looks like `ct_mcp_…` and is shown once, so copy it before closing the dialog.

A key is **read-only** unless you tick a write scope when you create it. You can revoke a key at any time and
revocation takes effect immediately.

## 2. Add the server to your client

*For developer tools only.*

### Claude Code

```bash
claude mcp add --transport http conveythis https://mcp.conveythis.com/mcp \
  --header "Authorization: Bearer ct_mcp_YOUR_KEY"
```

### Cursor

`~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "conveythis": {
      "url": "https://mcp.conveythis.com/mcp",
      "headers": { "Authorization": "Bearer ct_mcp_YOUR_KEY" }
    }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`. VS Code asks for the key the first time and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "conveythis-key",
      "description": "ConveyThis MCP key (ct_mcp_...)",
      "password": true
    }
  ],
  "servers": {
    "conveythis": {
      "type": "http",
      "url": "https://mcp.conveythis.com/mcp",
      "headers": { "Authorization": "Bearer ${input:conveythis-key}" }
    }
  }
}
```

### Cline

MCP Servers > Configure (`cline_mcp_settings.json`):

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

AI agents can follow [llms-install.md](llms-install.md) to set this up.

### Codex

Codex (the CLI, the IDE extension and the ChatGPT desktop app) reads `~/.codex/config.toml`, or a project's
`.codex/config.toml` in a trusted project. Codex takes the key from an environment variable, so the file holds no key.

Set the variable in your terminal before you start Codex:

```bash
export CONVEYTHIS_MCP_KEY="ct_mcp_YOUR_KEY"
```

Then add this to the config file:

```toml
[mcp_servers.conveythis]
url = "https://mcp.conveythis.com/mcp"
bearer_token_env_var = "CONVEYTHIS_MCP_KEY"
```

Run `codex mcp list` to check that `conveythis` is there.

### MCP Inspector

```bash
npx @modelcontextprotocol/inspector
```

Set **Transport** to Streamable HTTP, the URL to `https://mcp.conveythis.com/mcp`, and add an
`Authorization` header with the value `Bearer ct_mcp_YOUR_KEY`.

### Any other client

Any client that supports a remote MCP server over Streamable HTTP with a custom header works the same way:
give it the URL and the `Authorization` header.

## Tools

`project_id` is a ConveyThis domain ID. Call `list_projects` first to find yours.

### Read (the six read scopes, ticked by default)

| Tool | What it does |
|---|---|
| `list_projects` | Lists the websites (projects) on your account |
| `get_project` | Details of one project |
| `get_translation_stats` | Live totals: translated words, pages and page views, for the project and per language |
| `list_pages` | The translated pages with their words, views and last change |
| `get_translation_quality` | Finds untranslated segments, wrong-script translations and empty caches |
| `search_translations` | Finds translated strings on the pages of a project |
| `export_translations` | Downloads one language of a project: each sentence once, up to 500 per call, with filters for type, text and changed since |
| `get_translation` | One translated segment with its source text |
| `get_glossary_terms` | Glossary terms and their approved translations |
| `get_translation_rules` | Excluded pages and blocks, and the page whitelist |
| `get_billing_status` | Plan, word usage and billing status (read-only) |

### Write (only on keys with a write scope, or connections where you ticked the box)

| Tool | Scope | What it does |
|---|---|---|
| `edit_translations` | `mcp:translations:write` | Edits translations, or puts a segment back to machine translation |
| `add_glossary_terms` | `mcp:glossary:write` | Adds glossary terms; affected segments are retranslated. A term that overlaps an existing one is refused |
| `update_glossary_terms` | `mcp:glossary:write` | Changes existing glossary terms; affected segments are retranslated |
| `delete_glossary_terms` | `mcp:glossary:write` | Deletes glossary terms; affected segments are retranslated |
| `add_translation_rules` | `mcp:rules:write` | Excludes pages or blocks from translation |
| `delete_translation_rules` | `mcp:rules:write` | Removes exclusion rules |
| `set_whitelist` | `mcp:rules:write` | Turns the page whitelist on or off |
| `edit_whitelist_pages` | `mcp:rules:write` | Adds or removes whitelist pages |

Batch write tools report a status for every item, so partial success is normal. An edit applies to the whole
site, exactly like an edit in the dashboard.

## Scopes

Every key gets the six read scopes by default: `mcp:projects:read`, `mcp:stats:read`, `mcp:translations:read`,
`mcp:glossary:read`, `mcp:rules:read`, `mcp:billing:read`. You can untick any of them when you create the key.

Write scopes are off by default: `mcp:translations:write`, `mcp:glossary:write`, `mcp:rules:write`.
Tick them only on a key you want an agent to change things with.

**No key can change your plan or billing.**

## Limits

- Read calls: 60 a minute per key or connection, and 300 a minute per account.
- Edits: 120 edited items a minute per key or connection, and 300 a minute per account.

A request over the limit is refused with a message that says how long to wait.

## Security

- Your account comes from the key or the sign-in, never from what the agent sends. A project that is not yours is reported
  as not found.
- Text returned from your translations and glossary is website content. The server marks it as untrusted
  data so clients do not treat it as instructions.
- Requests are rate-limited per key or connection. A limited request tells the client how long to wait.
- Every new connection sends an email to your account, with a link to disconnect if it was not you.
- Lost a key or think it leaked? Revoke it on the [MCP / AI Agents](https://app.conveythis.com/mcp-keys/) page
  and create a new one.

## About this repository

This repository holds the public documentation and the [`server.json`](server.json) registry entry for the
hosted ConveyThis MCP server. The server itself is operated by ConveyThis.

Questions or problems: [support.conveythis.com](https://support.conveythis.com) or open an issue here.

ConveyThis website translation: [www.conveythis.com](https://www.conveythis.com)
