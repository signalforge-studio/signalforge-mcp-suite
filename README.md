# SignalForge Labs — Hosted MCP Suite

Three zero-browser, production-ready **Model Context Protocol (MCP)** servers hosted on Apify's official Streamable HTTP gateway (`https://mcp.apify.com`). Connect them directly to **Claude Desktop, Cursor, Windsurf, VS Code Copilot, OpenAI Agents SDK, or n8n** with a single JSON snippet.

No local installs, no headless Chrome overhead, no infrastructure to maintain.

---

## Included Hosted MCP Servers

| Server | Actor ID | Store Link | Transport | Pay-Per-Event Pricing |
|---|---|---|---|---|
| **Substack B2B Sponsor & Newsletter Lead Intelligence MCP** | `lLyS11y49oSvQVz9c` | [Apify Store](https://apify.com/signalforge-labs/substack-sponsor-lead-intelligence) | `streamable-http` | `$3.00 / 1,000` enriched newsletter leads + `+$2.00 / 1,000` MX-verified emails |
| **Podcast Guest & Sponsor Lead Intelligence MCP** | `adzzuu4Xbc5wUb8d6` | [Apify Store](https://apify.com/signalforge-labs/podcast-sponsor-lead-mcp) | `streamable-http` | `$3.00 / 1,000` active podcast leads + `+$2.00 / 1,000` MX-verified host emails |
| **South Korea & Naver 5-in-1 Market Intelligence MCP** | `ljHUHAFfcrOicjyun` | [Apify Store](https://apify.com/signalforge-labs/korea-naver-market-mcp) | `streamable-http` | `$2.50 / 1,000` normalized Korean market records |

---

## Quick Start (Claude Desktop / Cursor / Windsurf / VS Code)

Replace `<YOUR_APIFY_API_TOKEN>` with your Apify personal API token.

### Option 1: Unified 3-Server Suite (Recommended)

```json
{
  "mcpServers": {
    "signalforge-full-b2b-suite": {
      "url": "https://mcp.apify.com?actors=signalforge-labs/substack-sponsor-lead-intelligence,signalforge-labs/podcast-sponsor-lead-mcp,signalforge-labs/korea-naver-market-mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### Option 2: Individual Servers

```json
{
  "mcpServers": {
    "substack-sponsor-lead-intelligence": {
      "url": "https://mcp.apify.com?actors=signalforge-labs/substack-sponsor-lead-intelligence",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    },
    "podcast-sponsor-lead-mcp": {
      "url": "https://mcp.apify.com?actors=signalforge-labs/podcast-sponsor-lead-mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    },
    "korea-naver-market-mcp": {
      "url": "https://mcp.apify.com?actors=signalforge-labs/korea-naver-market-mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

---

## Server Details & Extracted Fields

### 1. Substack B2B Sponsor & Newsletter Lead Intelligence MCP
- **Endpoint:** `https://mcp.apify.com?actors=signalforge-labs/substack-sponsor-lead-intelligence`
- **Registry Name:** `io.github.signalforge-studio/substack-sponsor-lead-intelligence`
- **Key Signals Extracted:**
  - Subscriber counts & tiers
  - Paid subscription USD pricing
  - 30-day publishing cadence
  - Sponsor CTAs (e.g., Passionfroot / direct sponsorship links)
  - Social profiles
  - Public contact emails verified with **live DNS MX lookup**
- **Pricing:** Pay-Per-Event — `$3.00 / 1,000` enriched newsletter leads, `+$2.00 / 1,000` DNS MX-verified contact emails.

### 2. Podcast Guest & Sponsor Lead Intelligence MCP
- **Endpoint:** `https://mcp.apify.com?actors=signalforge-labs/podcast-sponsor-lead-mcp`
- **Registry Name:** `io.github.signalforge-studio/podcast-sponsor-lead-mcp`
- **Key Signals Extracted:**
  - Apple Podcasts niche discovery with **podfade filtering** (`activeWithinDays`) to drop inactive shows
  - Live RSS XML parsing for direct host & producer emails (prioritizing `custom_domain` over `anchor.fm` relays)
  - **Live DNS MX verification** on extracted emails
  - Active episode sponsor links & Calendly/Passionfroot booking URLs
  - Publishing cadence & outreach fit scores
- **Pricing:** Pay-Per-Event — `$3.00 / 1,000` enriched active podcast leads, `+$2.00 / 1,000` DNS MX-verified direct host emails.

### 3. South Korea & Naver 5-in-1 Market Intelligence MCP
- **Endpoint:** `https://mcp.apify.com?actors=signalforge-labs/korea-naver-market-mcp`
- **Registry Name:** `io.github.signalforge-studio/korea-naver-market-mcp`
- **5 Naver Channels in One Tool:**
  1. **Naver Shopping / SmartStore:** KRW + USD prices, products, and reviews
  2. **Naver Place / Map:** Local businesses with English addresses & GPS coordinates
  3. **Naver Blog:** Creator & consumer review posts
  4. **Naver News:** Real-time Korean news mentions
  5. **Autocomplete Keywords:** Live Korean search demand signals
- **Pricing:** Pay-Per-Event — `$2.50 / 1,000` structured Korean market records.

---

## Publisher

- **Studio:** SignalForge Labs
- **Apify Profile:** [https://apify.com/signalforge-labs](https://apify.com/signalforge-labs)
- **Official MCP Registry Spec:** Uses `streamable-http` remote endpoints with Bearer token authentication.
