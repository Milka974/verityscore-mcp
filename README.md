# Verity Score MCP server

Let Claude, ChatGPT or another MCP client read your store's [Verity Score](https://verityscore.io) results: how AI assistants describe and recommend your store, what to fix first, and what changed.

**Server URL:** `https://app.verityscore.io/mcp`

## Before you start

You need the [Verity Score app](https://apps.shopify.com/verity-score) installed on your Shopify store.

## Connect

1. In your assistant, add a custom connector (custom MCP server) with the URL above.
2. Sign in when the assistant asks. Verity Score opens in your Shopify admin.
3. Check the store name, then select **Allow**.

To disconnect, open Verity Score in Shopify, then **Settings › Integrations › Share verified store data with AI**.

## What it can answer

| Question | Tool |
|----------|------|
| Is my store ready for AI shopping? | `verity_get_readiness_summary` |
| What should I fix first, and why? | `verity_list_priority_issues`, `verity_get_issue_details` |
| Do AI assistants recommend my store? | `verity_get_prompt_tracking`, `verity_get_prompt_group`, `verity_get_answer_evidence` |
| Which brands do they name instead? | `verity_get_competitors` |
| What traffic and orders came from AI? | `verity_get_monitoring_summary`, `verity_get_monthly_report` |
| Did the corrections I applied work? | `verity_get_fix_results` |
| Did any result get worse? | `verity_get_recent_regressions` |
| What product or FAQ information is missing? | `verity_get_knowledge_coverage`, `verity_find_products`, `verity_get_product_details`, `verity_search_faqs` |
| Is my setup complete? | `verity_get_setup_status`, `verity_get_integration_status`, `verity_get_usage_summary` |
| Which stores does this connection read? | `verity_list_stores`, `verity_add_store_link`, `verity_manage_link` |

## Access and privacy

- Sign-in uses OAuth with PKCE. Access is read-only (`verity.read`).
- Each store is approved in its own Shopify admin.
- Never shared: customer records, order details, internal notes and full AI answer text.

## The older `@verityscore/mcp-server` package

The first public server, `mcp.verityscore.io`, is no longer in service, and the `@verityscore/mcp-server` npm package that points to it is retired. Its five tools (`get_geo_score`, `check_ai_readiness`, `get_recommendations`, `explain_topic`, `get_vertical_info`) are not part of the current server.

## License

MIT
