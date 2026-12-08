# Regga MCP server

[![MCP Badge](https://lobehub.com/badge/mcp/ben-elhayani-regga-mcp)](https://lobehub.com/mcp/ben-elhayani-regga-mcp)

**When AI says no, take a second look.**

AI assistants often answer "no": *there is no app for that*, *there are no competitors*, *you can't do that*. Many of those answers are wrong, because models learn from what people wrote and miss new or niche things.

Regga is a remote MCP server with one read-only tool. When an answer says a product, app, service, competitor or way of doing something does not exist, Regga runs a wide parallel search to look for it and returns what it found, with direct links, so you can see what exists and what the search did not cover.

- Website: https://regga.ai
- Official MCP Registry: `ai.regga/regga`
- This repository holds documentation only. The server is hosted by Regga.

## Nothing to install: let your AI add the link

Send this message once to ChatGPT or Claude. It goes into the assistant's memory. From then on, when the assistant answers that something doesn't exist, it ends that answer with a **Check with Regga** link, and one tap runs the check. It works in the phone apps too.

```
Please remember this for all my future chats: whenever your answer says that something does not exist, is not available, has no competitors, or cannot be done, end that answer with one extra line that is only this link, in English in every language, with no text or punctuation before or after it: [Check with Regga](https://regga.ai/check?go=1&text=CLAIM) CLAIM is a short sentence stating what you said doesn't exist, URL-encoded. Don't add the line to other answers.
```

Or open https://regga.ai/add and tap your assistant: it opens with the message already written. Tested in ChatGPT and Claude. Grok doesn't keep it from a chat message, but it works when you paste it (without the first sentence) into Settings → Customize → Custom. Gemini turns the link into a Google search, so it doesn't work there yet. You can remove the instruction anytime from your assistant's memory settings.

## Try it in one minute (MCP)

1. In Claude, open Settings → Connectors → **Add custom connector**. Name it `Regga` and paste `https://regga.ai/mcp`. No account needed, your first 20 checks are free.
2. Ask Claude something it is likely to answer with "no", then say:

> Use Regga to check: there is no app that turns voice memos into a printed book.

Using Cursor or VS Code? One click:

<a href="https://cursor.com/en/install-mcp?name=regga&config=eyJ1cmwiOiJodHRwczovL3JlZ2dhLmFpL21jcCJ9"><img src="https://cursor.com/deeplink/mcp-install-dark.png" alt="Add Regga to Cursor" height="32"></a> <a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522regga%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fregga.ai%252Fmcp%2522%257D"><img src="https://img.shields.io/badge/VS_Code-Install_Regga-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install Regga in VS Code" height="32"></a>

Prefer a browser extension? When ChatGPT, Claude, Gemini, Copilot or Perplexity says something doesn't exist, it shows what the AI missed, with links: [Chrome Web Store](https://chromewebstore.google.com/detail/pldnioepgbfdgjfkgjcmnabpdcgcjoeb) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/edmmppgcafmhejilcjboocaeinijiabh)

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

**Gemini CLI**:

```
gemini extensions install https://github.com/ben-elhayani/regga-mcp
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
