# HandworkBridge — Custom Private Business AI & Workflow Infrastructure

**HandworkBridge** ([handworkbridge.com](https://handworkbridge.com/)) is a boutique AI systems and workflow integration studio. We engineer, secure, and continuously maintain private cloud bridges connecting **Claude, ChatGPT, Gemini, and Cursor** directly to the live software businesses run on every day—with zero shared third-party SaaS middleware and zero manual CSV exports.

> **Confidentiality & Private Repositories:** All client connectors, single-tenant OAuth 2.1 MCP servers, read-only SQL views, and background automation workers are maintained in strictly isolated, private repositories under Mutual NDA.

---

## Four Honest Connection Architectures

Not every business tool belongs inside a synchronous chat plugin. Every engagement begins with a **Workflow & API Audit** assigning each system in your stack to the safest, most deterministic architecture:

| Architecture Mode | Best Fit Systems | Key Safety & Reliability Boundary |
| :--- | :--- | :--- |
| **1. Live OAuth 2.1 MCP Server** (`Streamable HTTP` + `SSE`) | HubSpot & CRMs, Google Ads, GA4, GTM, Google Merchant Center, WordPress + Rank Math PRO, Shopify, Search Console, Bing | Per-user corporate SSO (`RFC 9728 / 8414` + `S256 PKCE`), read-first defaults, and `validate_only=True` dry-run mutations. |
| **2. `SELECT`-Only SQL Replica → MCP** | PostgreSQL, MySQL, Supabase, BigQuery, Snowflake, MS SQL Server, WooCommerce DB | Database computes 100% exact `SUM()` / `GROUP BY` behind a 5s read-only timeout and strips customer PII before AI summarizes. |
| **3. 24/7 Webhook & Approval Worker** | QuickBooks Online, Xero, Stripe Payouts, Server-Side Meta CAPI, Inbound PDF Invoices, 08:00 AM Slack/Telegram Digests | Runs automatically around the clock and gates financial or CRM writes behind 1-click human `[Approve / Hold]` buttons. |
| **4. Cross-Origin Iframe & SFTP Bridge** | Embedded 3rd-party booking/payment `<iframe>` widgets, on-premise ERPs (`SAP B1`, `1C/BAS`), legacy industry portals | Origin-verified `postMessage` / network completion listeners or outbound encrypted SFTP drops staged into clean SQL views. |

Explore all **50+ assessed business tools & 12 stack blueprints**: **[handworkbridge.com/integrations/](https://handworkbridge.com/integrations/)**

---

## Verified Production Case Studies (De-Identified Under NDA)

- **[Merchant Center Feed Diagnostics & 3.0x → 9.0x Verified ROAS](https://handworkbridge.com/case-studies/merchant-center-feed-audit-3x-to-9x-roas/)** — Resolving silent GTIN/JSON-LD `Offer` mismatches, shipping/tax drift, and margin-tiered Shopping labels.
- **[WordPress, Rank Math PRO, Schema `@graph` & `llms.txt` Maintenance Hub](https://handworkbridge.com/case-studies/wordpress-rankmath-schema-llms-txt-mcp/)** — SSRF-hardened remote SEO diagnostics, validated entity JSON-LD, loop-checked 301 rules, and automated `llms.txt` (`-91%` ops time).
- **[Cross-Origin Iframe Conversion Tracking + Consent Mode v2](https://handworkbridge.com/case-studies/gtm-consent-mode-iframe-conversion-tracking/)** — Capturing locked third-party booking/checkout iframe completions (`99.4%` backend parity, `0` pre-consent cookies).
- **[140+ Tool Single-Tenant OAuth 2.1 Hub at $0.00 Idle Compute](https://handworkbridge.com/case-studies/multi-workspace-oauth-mcp-hub/)** — Scale-to-zero serverless containers cutting weekly cross-system reporting prep by `94%`.

Read all **8 production case studies & 8 protocol field notes**: **[handworkbridge.com/case-studies/](https://handworkbridge.com/case-studies/)**

---

## Core Services & Free Diagnostic Tools

- **Solutions & Packages:** [Live AI Business Assistant](https://handworkbridge.com/solutions/live-ai-business-data/) · [Workflow Autopilot](https://handworkbridge.com/solutions/business-process-automation/) · [Private Company AI Hubs](https://handworkbridge.com/solutions/custom-mcp-server-development/) · [Packages & Monthly Care](https://handworkbridge.com/pricing/)
- **Security & SaaS Independence:** [Private Security Architecture](https://handworkbridge.com/security/)
- **Interactive Tools (Zero Sign-Up):** [15-Second Stack Planner](https://handworkbridge.com/tools/) · [Time-Saved ROI Estimator](https://handworkbridge.com/tools/csv-manual-work-roi-calculator/) · [Plain-English AI Safety Quiz](https://handworkbridge.com/tools/mcp-security-readiness-checker/)
- **Machine-Readable AI Indexes:** [`llms.txt`](https://handworkbridge.com/llms.txt) · [`llms-full.txt`](https://handworkbridge.com/llms-full.txt)

**Studio Contact:** [handworkbridge.com/contact/](https://handworkbridge.com/contact/) · `hello@handworkbridge.com`
