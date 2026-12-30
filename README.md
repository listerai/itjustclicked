# itjustclicked MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-listerai-itjustclicked-05cca87f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-listerai-itjustclicked-05cca87f)

Shortlists of software and agencies, grouped by the kind of buyer each one suits.

- **Address:** `https://itjustclicked.com/api/mcp`
- **Type:** Streamable HTTP, hosted. There is nothing to install.
- **Sign-in:** none, and no key
- **Website:** https://itjustclicked.com
- **Official MCP registry:** `com.itjustclicked/shortlists`

itjustclicked helps people choose software, agencies and services. Name a category and it returns a shortlist in groups, such as easy starts for small teams, with a line on why each company is there. It can also show every list a company is on. Lists are grouped by buyer need and are not ranked.

## Connect

**Claude Code**

```sh
claude mcp add --transport http itjustclicked https://itjustclicked.com/api/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "itjustclicked": { "url": "https://itjustclicked.com/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "itjustclicked": { "type": "http", "url": "https://itjustclicked.com/api/mcp" }
  }
}
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/listerai/itjustclicked
```

**Claude and ChatGPT on the web:** add a custom connector and paste `https://itjustclicked.com/api/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `search_categories` | Find lists by topic |
| `get_category` | One category or list in full |
| `list_sections` | Every section and the lists in it |
| `find_companies` | Every list a company is on |
| `how_to_get_listed` | How to ask for a listing, and what to send |

## Things to ask

- Give me a shortlist of CRM software for a small team.
- Which itjustclicked lists include HubSpot?
- Shortlist some email marketing agencies and say who each one suits.

## Without MCP

See every address in the API:

```sh
curl "https://itjustclicked.com/openapi.json"
```

- API description: https://itjustclicked.com/openapi.json
- For language models: https://itjustclicked.com/llms.txt
- For AI agents: https://itjustclicked.com/developers
- Agent card (A2A): https://itjustclicked.com/.well-known/agent-card.json

## What is in this repository

The connection details for the hosted server: `server.json` for MCP registries, `gemini-extension.json` for Gemini CLI, and a skill in `skills/`. The server itself runs at https://itjustclicked.com.

Questions or a mistake to report: open an issue or write to hello@itjustclicked.com.
