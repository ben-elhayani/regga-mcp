# Regga MCP server

**When AI says no, take a second look.**

AI assistants often answer "no": *there is no app for that*, *there are no competitors*, *you can't do that*. Many of those answers are wrong, because models learn from what people wrote and miss new or niche things.

Regga is a remote MCP server with one read-only tool. When an answer says a product, app, service, competitor or way of doing something does not exist, Regga runs a wide parallel search to look for it and returns what it found, with direct links, so you can see what exists and what the search did not cover.

- Website: https://regga.ai
- Official MCP Registry: `ai.regga/regga`
- This repository holds documentation only. The server is hosted by Regga.

## Endpoints

| Endpoint | Sign-in | Use |
|---|---|---|
| `https://regga.ai/mcp` | None | Free checks (your first 20 checks are free) |
| `https://regga.ai/signin/mcp` | OAuth 2.1 (PKCE, dynamic client registration) | For people who bought a check pack: paste your license key once when your app asks you to sign in |

Transport: Streamable HTTP.

## Connect

**Claude** (web, desktop and mobile): Settings → Connectors → Add custom connector. Name `Regga`, URL `https://regga.ai/mcp`.

**VS Code / GitHub Copilot** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "regga": {
      "type": "http",
      "url": "https://regga.ai/mcp"
    }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "regga": {
      "url": "https://regga.ai/mcp"
    }
  }
}
```

Any other MCP client that supports remote Streamable HTTP servers works with the same URL.

## Use

After an answer that says something doesn't exist or can't be done, ask your assistant to check it with Regga. For example:

> Use Regga to check: there is no app that turns voice memos into a printed book.

## The tool: `check_a_no`

Read-only (`readOnlyHint: true`, `destructiveHint: false`). It never changes anything on your behalf.

| Parameter | What it is |
|---|---|
| `claim` | The "no" being checked |
| `product_shape` | What the product or way would do, for whom, through which channel or device |
| `queries` | 8-20 varied search queries, in English and the user's language |
| `marketplace_queries` | Optional. 3-5 short keyword phrases run inside each chosen place |
| `places` | Optional. Which special places to search besides the general web: `app_stores`, `plugin_marketplaces`, `launch_and_startup_sites`, `social_and_business_pages`, `how_to_and_forums`, `facts_research_and_rights` |

It returns deduplicated results (title, link, short snippet, where it was found), a verdict line, and a coverage report: which searches ran, which places were searched and skipped, and how many hits each place gave. A result is a lead to check, and "not found" in the places searched is not proof that something does not exist.

## Privacy

Regga receives the claim and the search queries your assistant sends, runs the searches, and returns the results. Details: https://regga.ai/privacy · Terms: https://regga.ai/terms

## Support

hello@regga.ai · https://regga.ai/support
