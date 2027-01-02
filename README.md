# Athenous MCP

Remote MCP server for [Athenous](https://athenous.io), an AI marketing workspace. From Claude, ChatGPT, Cursor or another MCP client you can read your workspace, posts, campaigns and synced analytics, and save post drafts and content plans after you confirm them.

**What it can publish:** one thing. On API, Agency and Enterprise plans it can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign and allows publishing in the Athenous app. It cannot publish or delete posts, reply to messages, or change live budgets.

**Endpoint:** `https://mcp.athenous.io/mcp`  
**Auth:** OAuth. Your client opens the Athenous sign-in. API keys are refused with `401`.  
**Plans:** every plan can connect. Free and Starter have the same limited tools, without campaigns, caption generation or brand voice changes. Free allows 50 requests a day. Starter has 100 requests a day. Pro has every tool except the six that draft, change or publish campaigns. API, Agency and Enterprise have all of them.  
**REST API:** `/v1` with API keys on API, Pro, Agency and Enterprise. Free and Starter do not include API keys. See https://athenous.io/api/  
**Docs:** https://athenous.io/integrations/mcp/  
**Product card:** https://athenous.io/llms.txt  
**Pricing:** Free $0 · Starter $20 · API from $39 · Pro $49 · Agency $99 / mo · Enterprise custom. 7-day trial on Starter, Pro and Agency. https://athenous.io/pricing/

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

## Privacy

See the [Athenous privacy policy](https://athenous.io/privacy-policy/).
