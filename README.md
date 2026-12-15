# Free n8n Workflow Templates for Browserless Apify Actors

Ready-to-import **n8n** workflow templates powered by lightweight, browserless, proxy-free **Apify Actors** (`256 MB` RAM, Pay-Per-Event pricing — Apify’s free `$5/mo` tier covers thousands of items per month).

---

## Included Templates (7 Workflows)

| # | Workflow Template | Apify Actor | Use Case |
| :--- | :--- | :--- | :--- |
| 1 | [`n8n-google-maps-to-enriched-leads.json`](./templates/n8n-google-maps-to-enriched-leads.json) | [B2B Domain, Email & Tech Stack Enricher](https://apify.com/lokesh_chikkula/domain-lead-enricher) | Scrape Google Maps businesses → extract MX-checked emails (syntax, non-disposable, valid domain MX), 54-signature tech stack & active ad/SaaS signals → Google Sheets |
| 2 | [`n8n-app-store-regression-monitor.json`](./templates/n8n-app-store-regression-monitor.json) | [Apple App Store Reviews & Competitor Intel](https://apify.com/lokesh_chikkula/app-store-intel) | Daily competitor iOS review monitor → flag `>= 0.5`-star version regressions + `bug_crash` & `pricing_paywall` complaints → Google Sheets |
| 3 | [`n8n-ats-hiring-signals-alerts.json`](./templates/n8n-ats-hiring-signals-alerts.json) | [Greenhouse, Lever & Ashby Jobs Scraper](https://apify.com/lokesh_chikkula/ats-jobs-intel) | Weekly target-account hiring tracker across Greenhouse, Lever (US/EU) & Ashby → filter high hiring velocity + salary bands & B2B buying signals → Google Sheets |
| 4 | [`n8n-shopify-discount-monitor.json`](./templates/n8n-shopify-discount-monitor.json) | [Shopify Store Products, Discounts & Best-Sellers](https://apify.com/lokesh_chikkula/shopify-store-intel) | Daily Shopify competitor tracker → monitor best-seller rankings, `20%+` discounts, stock availability & 20 detected marketing apps → Google Sheets |
| 5 | [`n8n-podcast-host-outreach.json`](./templates/n8n-podcast-host-outreach.json) | [Podcast Directory & Host Email Lead Extractor](https://apify.com/lokesh_chikkula/podcast-host-intel) | Discover active podcasts via Apple Podcasts + RSS → filter verified host emails, cadence & PR/sponsor signals → Google Sheets |
| 6 | [`n8n-yc-startups-leads.json`](./templates/n8n-yc-startups-leads.json) | [Y Combinator Startups, Hiring & Contact Enricher](https://apify.com/lokesh_chikkula/yc-startups-intel) | Filter 6,400+ YC startups by batch (`F26`, `W26`), AI/B2B tags & hiring status → live website emails & ATS detection → Google Sheets |
| 7 | [`n8n-substack-newsletter-monitor.json`](./templates/n8n-substack-newsletter-monitor.json) | [Substack Newsletters, Leaderboards & Author Intel](https://apify.com/lokesh_chikkula/substack-intel) | Pull top paid & trending Substack newsletters by category with subscriber scale, custom domains & engagement averages → Google Sheets |

---

## Quick Setup (2 Minutes)

1. Download any `.json` file from [`/templates`](./templates) and click **Import from File** in n8n.
2. Create an **HTTP Header Auth** credential in n8n:
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_APIFY_API_TOKEN` *(get yours at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations))*
3. Attach your Google Sheets credential and replace `YOUR_GOOGLE_SHEET_ID` with your sheet ID.
4. Click **Execute workflow** (or activate the Schedule Trigger).

---

## Connect Live Remote MCP Servers Directly to Claude / Cursor / Windsurf

Four Actors run as always-ready **Apify Server Actors** with native Streamable HTTP `/mcp` endpoints (plus OpenAPI 3.0.3 REST endpoints) — zero local Docker or Node setup required:

| MCP Server | Live Remote Endpoint (`/mcp`) | Exposed MCP Tool |
| :--- | :--- | :--- |
| **B2B Domain & Lead Enricher** | `https://lokesh-chikkula--domain-lead-enricher.apify.actor/mcp` | `enrich_domain` |
| **Shopify Store Intelligence** | `https://lokesh-chikkula--shopify-store-intel.apify.actor/mcp` | `analyze_shopify_store` |
| **App Store Reviews & Competitor Intel** | `https://lokesh-chikkula--app-store-intel.apify.actor/mcp` | `analyze_app_store` |
| **Greenhouse / Lever / Ashby ATS Jobs Intel** | `https://lokesh-chikkula--ats-jobs-intel.apify.actor/mcp` | `search_ats_jobs` |

### Option 1: Direct Native Remote MCP Endpoints (Fastest / Low-Latency Standby)

```json
{
  "mcpServers": {
    "b2b-domain-enricher": {
      "url": "https://lokesh-chikkula--domain-lead-enricher.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "shopify-store-intel": {
      "url": "https://lokesh-chikkula--shopify-store-intel.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "app-store-intel": {
      "url": "https://lokesh-chikkula--app-store-intel.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "ats-jobs-intel": {
      "url": "https://lokesh-chikkula--ats-jobs-intel.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option 2: Connect All 7 Actors Together via Apify Hosted MCP Gateway

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?actors=lokesh_chikkula/domain-lead-enricher,lokesh_chikkula/app-store-intel,lokesh_chikkula/ats-jobs-intel,lokesh_chikkula/shopify-store-intel,lokesh_chikkula/podcast-host-intel,lokesh_chikkula/yc-startups-intel,lokesh_chikkula/substack-intel",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```
