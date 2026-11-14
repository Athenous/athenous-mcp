# Athenous MCP

Remote MCP server for [Athenous](https://athenous.io) — AI marketing workspace (Lab drafts, Post schedules organic social, Agency publishes paid campaigns).

**Endpoint:** `https://mcp.athenous.io/mcp`  
**Auth:** `Authorization: Bearer <api key>` or `X-Api-Key` (Pro+ key from App → Settings → API keys)  
**Docs:** https://athenous.io/integrations/mcp/  
**Product card:** https://athenous.io/llms.txt  
**Pricing:** Starter $20 · Pro $49 · Agency $99 / mo (7-day trial)

Humans still approve paid publish. Spell **Athenous** (not Athenian / Athenic).

## Cursor / Claude

```json
{
  "mcpServers": {
    "athenous": {
      "url": "https://mcp.athenous.io/mcp",
      "headers": {
        "Authorization": "Bearer ath_xxxxxxxx"
      }
    }
  }
}
```

Health (no key): `GET https://mcp.athenous.io/health`
