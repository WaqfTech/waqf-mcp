# Islamic Sources (@IslamicSources) — Waqf MCP Federation Gateway

<p align="center">
  <img src="https://mcp.waqf.dev/og-image.png" alt="Islamic Sources (@IslamicSources) — Waqf MCP Gateway" width="100%" />
</p>

> **أصولٌ رقمية لأثرٍ باقٍ** — An open, edge-native Model Context Protocol (MCP) gateway aggregating authentic Islamic knowledge sources into a single, high-performance interface for AI assistants and developers.
>
> 🌐 **Live Portal**: [mcp.waqf.dev](https://mcp.waqf.dev) | 📖 **Agent Docs**: [llms.txt](https://mcp.waqf.app/llms.txt) | 🔒 **Security**: [SECURITY.md](./SECURITY.md) | 🤝 **Contributing**: [CONTRIBUTING.md](./CONTRIBUTING.md)

[![License](https://img.shields.io/badge/license-WaqfDPL--Khayri--Mulzim%201.0-2e7d76.svg)](./LICENSE.md)
[![CI](https://github.com/waqftech/waqf-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/waqftech/waqf-mcp/actions/workflows/ci.yml)
[![Edge](https://img.shields.io/badge/runtime-Cloudflare%20Workers-orange.svg)](https://developers.cloudflare.com/workers/)
[![Database](https://img.shields.io/badge/storage-D1%20SQLite%20%2B%20Drizzle-blue.svg)](https://developers.cloudflare.com/d1/)
[![Package Manager](https://img.shields.io/badge/package%20manager-aube-c6ee67.svg)](https://github.com/jdx/aube)

---

## ⚖️ Aggregator & Licensing Notice

> [!IMPORTANT]
> **Islamic Sources (@IslamicSources)** operates strictly as a neutral aggregator and edge federation gateway.
>
> 1. **Independence & Ownership**: WaqfTech does **not** own, manage, or operate upstream Islamic MCP servers (e.g. `bahouth.tafsir.net`, `mcp.tafsir.net`, `mcp.turath.io`, `maheralfahel.net`), nor are we affiliated with their day-to-day operations.
> 2. **Licensing Scope**: The [Waqf Digital Public License, Level 4: Charitable Binding Waqf by Attribution (WaqfDPL-Khayri-Mulzim 1.0)](./LICENSE.md) applies **strictly to the gateway aggregator code and technical infrastructure**, NOT to the underlying Islamic texts or content.
> 3. **Source Licensing**: Each upstream MCP server retains its own independent license, copyright, and terms of use, which must be verified directly at its respective source.
> 4. **Unaltered Verbatim Transmission**: We do **not** author, add to, edit, or alter responses or texts from the underlying Islamic sources. All Quranic verses, Hadith narrations, Tafsir commentaries, and scholarly search results are relayed verbatim from their original upstream providers.
> 5. **Provided "As Is"**: The gateway service is provided strictly on an "as is" and "as available" basis without warranties of any kind. For authoritative scholarly verification, consult the respective source institutions directly.

---

## 🌟 Overview

Instead of forcing users to configure 10+ independent Islamic MCP servers in their AI IDEs (Claude Desktop, Cursor, Antigravity, VS Code), **@IslamicSources** serves as a federated gateway:

1. **Single Entrypoint**: Add `https://mcp.waqf.app/mcp` once to access Quran, Hadith, Tafsir, and Islamic heritage books.
2. **Stateless Edge Architecture**: Zero Durable Objects; runs on Cloudflare Workers with modern Streamable HTTP.
3. **High-Speed Universal Cache (D1 SQLite)**: Caches immutable Islamic texts with SHA-256 keys, providing `< 5ms` repeat lookups.
4. **Collision Defense & Normalization**: Namespaces provider tools (`bahouth__get_verse`, `tafsir_net__fetch_ayah`, `turath__get_book`) and provides unified canonical tools (`waqf_quran_get_ayah`, `waqf_hadith_search`, `waqf_turath_search_books`).
5. **Context Window Protection**: Supports `?suite=core` to expose only curated canonical tools and prevent prompt token bloat.
6. **Multi-lingual Landing Page**: Built with Astro 7+, Arabic-first (RTL default), English, Turkish, Indonesian, and Malaysian, using `dev.waqftech.org` design tokens with zero embedded strings (`lang/{lang}.json`).
7. **Agent & LLM Discovery**: Standardized [`llms.txt`](https://mcp.waqf.app/llms.txt) and comprehensive [`llms-full.txt`](https://mcp.waqf.app/llms-full.txt) explaining the gateway, tools, and schemas in full detail for autonomous agents.
8. **Rich Social Preview**: Automated Open Graph and Twitter summary cards for clean sharing across Twitter/X, Telegram, WhatsApp, and developer forums.

---

## 🔌 Currently Federated Islamic MCP Servers

| Upstream Server | Host | Transport | Focus & Key Tools |
| :--- | :--- | :---: | :--- |
| **Tafsir.net Specialized Suite** | `https://mcp.tafsir.net/mcp` | SSE (`text/event-stream`) | Authentic Tafsir sources, Qira'at variants, Nuzool, word morphology (`fetch_ayah`, `fetch_tafsir`) |
| **Bahouth Quran & Tafsir** | `https://bahouth.tafsir.net/mcp` | JSON-RPC 2.0 | Quranic root analysis, verse words, morphology, and verse topics (`get_verse`, `find_root`) |
| **Turath Islamic Heritage Library** | `https://mcp.turath.io/mcp/` | JSON-RPC 2.0 | Search across thousands of classical Islamic books, authors, and page texts (`discover_turath`, `search_turath`) |
| **Sheikh Maher Al-Fahel Library** | `https://maheralfahel.net/mcp/` | SSE (`text/event-stream`) | Hadith sciences, scholarly critique, and verified publications (`list-books`, `get-book`, `search-content`) |
| **Fihris Islamic Web Search** | `https://search.waqf.app/api/mcp` | JSON-RPC 2.0 | Curated search across vetted Islamic scholarship portals and fatwas (`search_islamic_sources`, `list_indexed_sources`) |
| **Aljam3 Islamic Books Library** | `https://aljam3.com/mcp` | JSON-RPC 2.0 | Read-only access to a public books library: search passages, browse books and files, read pages with citations (`search`, `get_page`, `get_book`) |
| **Al-Maktaba Al-Shamela** | [mcp.shamela.ws](https://mcp.shamela.ws) | JSON-RPC 2.0 | Official Shamela corpus: ranked book search with cited previews, scoped follow-up search, page reading with citation links (`shamela_find`, `shamela_open`) |

---

## 🚀 Client Configuration (Quickstart)

Add the following configuration block to your AI tool of choice:

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "waqf-islamic-suite": {
      "url": "https://mcp.waqf.app/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "waqf-islamic-suite": {
      "url": "https://mcp.waqf.app/mcp"
    }
  }
}
```

### Antigravity / Gemini CLI (`mcp_config.json`)
```json
{
  "mcpServers": {
    "waqf-islamic-suite": {
      "url": "https://mcp.waqf.app/mcp"
    }
  }
}
```

### VS Code (Cline / Roo Code / Continue)
```json
{
  "mcpServers": {
    "waqf-islamic-suite": {
      "url": "https://mcp.waqf.app/mcp"
    }
  }
}
```

### Query Profiles (Context Optimization)
* **`https://mcp.waqf.app/mcp?suite=core`**: **(Recommended)** Exposes only unified canonical tools (`waqf_quran_get_ayah`, `waqf_hadith_search`, `waqf_turath_search_books`). Preserves context window!
* **`https://mcp.waqf.app/mcp?suite=quran`**: Exposes only Quran and Tafsir tools.
* **`https://mcp.waqf.app/mcp?suite=turath`**: Exposes only Hadith and classical heritage library tools.
* **`https://mcp.waqf.app/mcp?suite=search`**: Exposes only contemporary scholarly web search tools (`fihris`).
* **`https://mcp.waqf.app/mcp`**: Full federation suite (all canonical + all namespaced tools).

---

## 💻 Developer Code Integration & SDKs

> 🛡️ **Cloudflare WAF Bot Protection Notice**:
> Cloudflare's Automated Bot Defense automatically challenges or drops requests bearing default generic scrapers (e.g. `Python-urllib/3.x`). When calling `https://mcp.waqf.app/mcp` programmatically, **always supply a custom `User-Agent` header** (e.g. `User-Agent: my-app/1.0.0`).

### 1. Python (`httpx` / `requests`)
```python
import httpx

headers = {
    "User-Agent": "WaqfClient/1.0 (https://waqf.dev)",
    "Content-Type": "application/json",
}

# Discover canonical tools (preserves token budget)
tools_resp = httpx.post(
    "https://mcp.waqf.app/mcp?suite=core",
    json={"jsonrpc": "2.0", "id": 1, "method": "tools/list"},
    headers=headers,
)
print("Available Tools:", [t["name"] for t in tools_resp.json()["result"]["tools"]])

# Call canonical Quran verse lookup (with automatic upstream fallback)
ayah_payload = {
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
        "name": "waqf_quran_get_ayah",
        "arguments": {"surah": 112, "ayah": 1}
    }
}
ayah_resp = httpx.post("https://mcp.waqf.app/mcp", json=ayah_payload, headers=headers)
print("Ayah Result:", ayah_resp.json()["result"]["content"][0]["text"])
```

### 2. TypeScript (`@modelcontextprotocol/sdk`)
```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHttpClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

// Cloudflare WAF requires a custom User-Agent for programmatic clients
const transport = new StreamableHttpClientTransport(
  new URL("https://mcp.waqf.app/mcp?suite=core"),
  {
    headers: {
      "User-Agent": "WaqfApp/1.0.0 (contact@example.com)",
    },
  }
);

const client = new Client({ name: "waqf-app", version: "1.0.0" });
await client.connect(transport);

// List available canonical tools
const { tools } = await client.listTools();
console.log("Federated Tools:", tools.map(t => t.name));

// Call canonical Quran lookup with automatic fallback
const result = await client.callTool({
  name: "waqf_quran_get_ayah",
  arguments: { surah: 112, ayah: 1 },
});
console.log("Ayah Result:", (result.content[0] as { text: string }).text);
```

### 3. cURL (Command Line)
```bash
# 1. List canonical tools (saving tokens with ?suite=core)
curl -s -X POST "https://mcp.waqf.app/mcp?suite=core" \
  -H "Content-Type: application/json" \
  -H "User-Agent: WaqfClient/1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. Call canonical Quran verse lookup (with automatic fallback)
curl -s -X POST "https://mcp.waqf.app/mcp" \
  -H "Content-Type: application/json" \
  -H "User-Agent: WaqfClient/1.0" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "waqf_quran_get_ayah",
      "arguments": { "surah": 112, "ayah": 1 }
    }
  }'
```

---

## 🏗️ Repository Architecture

Following `AGENTS.cloudflare.md` and `cf-monorepo-scaffold`:

```
waqf-mcp/
├── apps/
│   ├── api/                       # Cloudflare Worker MCP Gateway (mcp.waqf.dev)
│   │   ├── src/
│   │   │   ├── adapters/          # IMcpProvider, JsonRpcMcpAdapter, SseMcpAdapter
│   │   │   ├── canonical/         # High-level normalized Waqf tools
│   │   │   ├── core/              # ProviderRegistry, FederationRouter, SchemaNormalizer
│   │   │   ├── services/          # D1CacheService, D1TelemetryService
│   │   │   └── index.ts           # Stateless Streamable HTTP Worker entrypoint
│   │   └── wrangler.jsonc
│   │
│   └── web/                       # Multi-lingual Astro 7+ Landing Page
│       ├── src/
│       │   ├── components/        # HeroSection, ServersSection, ConfigSection, SubmitForm, FaqSection
│       │   ├── layouts/           # BaseLayout (Tajawal, WaqfTech design tokens)
│       │   ├── lang/              # ar.json, en.json, tr.json, id.json, ms.json
│       │   └── pages/             # index.astro (ar), [lang]/index.astro (en, tr, id, ms)
│       └── astro.config.mjs
│
├── packages/
│   ├── db/                        # Cloudflare D1 SQLite database (Drizzle ORM)
│   │   ├── src/schema.ts          # mcp_logs, mcp_cache, mcp_submissions
│   │   └── drizzle/               # Auto-generated SQL migrations
│   │
│   └── types/                     # Shared TypeScript interfaces & DTOs
│       └── src/index.ts
│
├── pnpm-workspace.yaml            # Monorepo workspace configuration
├── AGENTS.md                      # AI and developer invariants
└── package.json
```

---

## 🛠️ Developer Commands (Powered by `aube`)

> [!IMPORTANT]
> This repository strictly uses **`aube`** as the package manager. Never use `npm` or raw `yarn`.

```bash
# Install dependencies across all packages
aube install

# Run automated Vitest test suite
aube test

# Run TypeScript typechecks across the monorepo
aube run typecheck

# Start local Cloudflare Worker API & Astro Web concurrently
aube run dev

# Build production assets
aube run build

# Aggregated usage report from production D1 (Go, read-only)
go run ./scripts/stats-report/main.go -days 30

# Pre-deploy gate: tests, typechecks and full-surface MCP smoke on both hosts
aube run release:check

# Emergency deploy without the live gate
aube run deploy:fast
```

`aube run deploy` runs the release check first. Use `deploy:fast` only when the
current production is down and the gate cannot pass.

Usage snapshot: [العربية](analytics/index.html) · [English](analytics/en/index.html) (public-safe, generated from daily rollups).

---

## 🤝 Contributing & Security

- **Security Vulnerabilities**: Please review our [Security Policy](./SECURITY.md) for private responsible disclosure procedures.
- **Contributing**: Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for architectural invariants, testing protocols, and guide to adding new Islamic MCP providers.

---

## 🛡️ License

هذا العمل هو وَقْفٌ لله تعالى تحت شروط رُخصة وَقْف الرَّقْمِيَّة العامَّة -
الإصدار الأول: وَقْفٌ خَيْرِيٌّ مُلْزِمٌ بالإِسْنَادِ (WaqfDPL-Khayri-Mulzim 1.0).
للاطلاع على نص الرخصة وشرحها: https://waqftech.org/license

This work is an endowment (waqf) dedicated to God Almighty under the terms of
the Waqf Digital Public License - Version 1.0: Khayri-Mulzim
(WaqfDPL-Khayri-Mulzim 1.0).
Full license text and guide: https://waqftech.org/en/license

The gateway software is part of the **WaqfTech** digital waqf initiative and is open source under the [Waqf Digital Public License, Level 4: Charitable Binding Waqf by Attribution (WaqfDPL-Khayri-Mulzim 1.0)](./LICENSE.md).

As declared in the [Aggregator Notice](#️-aggregator--licensing-notice), the Waqf-DPL license applies strictly to the gateway aggregator code and technical edge infrastructure. Each federated Islamic MCP server and text corpus retains its own independent license and copyright from its respective source institution.
