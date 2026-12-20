# Athenous MCP

Remote MCP server for [Athenous](https://athenous.io), an AI marketing workspace. From Claude, ChatGPT, Cursor or another MCP client you can read your workspace, posts, campaigns and synced analytics, and save new post drafts after you confirm them.

The hosted server does not publish posts, launch campaigns or change budgets. A person does that in the Athenous app.

**Endpoint:** `https://mcp.athenous.io/mcp`  
**Auth:** OAuth. Your client opens the Athenous sign-in. API keys are refused with `401`.  
**Plans:** Limited MCP on Starter. Full MCP on API, Pro, Agency and Enterprise. Free accounts cannot connect. Starter does not include caption generation, campaign sync or brand voice changes.  
**REST API:** `/v1` with API keys on API, Pro, Agency and Enterprise. Free and Starter do not include API keys. See https://athenous.io/api/  
**Docs:** https://athenous.io/integrations/mcp/  
**Product card:** https://athenous.io/llms.txt  
**Pricing:** Free $0 · Starter $20 · API from $39 · Pro $49 · Agency $99 / mo · Enterprise custom. 7-day trial on paid plans. https://athenous.io/pricing/

Spell **Athenous** (not Athenian / Athenic).

## Connect

**Claude:** open [Athenous in the Claude directory](https://claude.ai/directory/athenous) and choose Connect.

**Claude Code:**

```bash
claude mcp add --transport http athenous https://mcp.athenous.io/mcp
```

Then run `/mcp` in a session and sign in.

**Cursor and other clients that read `mcp.json`:**

```json
{
  "mcpServers": {
    "athenous": {
      "url": "https://mcp.athenous.io/mcp"
    }
  }
}
```

Choose Connect or Sign in when the client asks, pick one workspace, and approve read or read-and-write access.

If you set this up earlier with an `Authorization` or `X-Api-Key` header, remove the header. With the header in place, some clients report a failed connection instead of opening the sign-in.

Health (no sign-in): `GET https://mcp.athenous.io/health`
