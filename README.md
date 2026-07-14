# Agent-Ready Websites: The Practical Guide

> How to make your website discoverable, readable, operable, and reported for AI agents (ChatGPT, Claude, Perplexity, Gemini) — not just for humans.

Maintained by [Teckel AI](https://teckel-ai.com/ai-websites), an applied AI consultancy in Mexico City. Our own site runs this standard in production and measures its AI-agent traffic server-side. Spanish version: [LÉEME en español](./README.es.md).

## Why this matters (verified data, not hype)

- **53% of all web traffic in 2025 was automated**, not human (Imperva/Thales Bad Bot Report, 2026).
- **No major AI crawler executes JavaScript.** An analysis of 500M+ GPTBot fetches found zero JS execution (Vercel + MERJ, 2024). A client-side-only React/Vue site is a blank page to GPTBot, ClaudeBot and PerplexityBot.
- **AI systems read far more than they refer:** OpenAI crawls ~1,091 pages per referred visit; Anthropic ~38,065 per visit (Cloudflare Radar, July 2025). Optimizing for agents is highly leveraged.
- **AI-search visitors convert 4.4x better** than classic organic visitors (Semrush, 2025).

Your analytics can't see any of this: tag-based analytics (GA4 etc.) requires JavaScript execution, and crawlers never execute it. Businesses lose an entire demand channel with zero signal that they're losing it.

## The 4-layer standard

An agent-ready website satisfies four verifiable layers:

### 1. Discoverable
- Granular `robots.txt` per crawler purpose (training vs. search vs. live user action) — see [robots-for-ai-crawlers.md](./robots-for-ai-crawlers.md).
- `sitemap.xml` with **truthful** `lastmod` (over 50% of AI crawl is wasted re-fetching unchanged pages — Cloudflare, 2026).
- `llms.txt`: a Markdown index of what the business does, results, team, pricing anchors, contact. Honest expectation: no major answer engine confirms consuming it, and 97% of llms.txt files get zero requests (Ahrefs, 2026) — but it costs nothing, code agents do read it, and it doubles as a copy-pasteable company brief.
- Schema.org JSON-LD: `Organization`/`LocalBusiness` sitewide, `Service`/`Product` + `Offer` on commercial pages, `FAQPage` where you answer real buyer questions. Honest expectation: the only controlled experiment (Ahrefs, 2026) found no significant citation lift from schema alone — build it for disambiguation and rich results, not as a citation lever.

### 2. Readable
- **SSR/SSG/prerender of all critical content.** The one non-negotiable. `curl` your page: if the copy isn't in the HTML response, you don't exist for AI crawlers.
- Semantic HTML (one `h1`, ordered `h2/h3`, real lists and tables).
- **Answer-first content** (GEO): answer the buyer's question in the first two paragraphs. The Princeton GEO paper (KDD 2024, 10,000 queries) measured what lifts generative visibility: adding expert quotations (~+40%), statistics with sources (~+25%), external citations (~+25%). Keyword stuffing *reduces* visibility. Low-ranked sites gain the most (+115%).
- Reciprocal `hreflang` if multilingual; green Core Web Vitals.

### 3. Operable
- Structured contact/services/catalog data an agent can act on.
- **Agent-friendly forms:** browser agents operate the accessibility tree, not pixels. Inputs without labels, clickable `div`s instead of `button`s, or purely visual CAPTCHAs are inoperable for agents (use Turnstile-class alternatives).
- MCP-ready foundations: clean structured data today is one integration away from a Model Context Protocol server tomorrow.

### 4. Reported
- **Server-side agent traffic measurement** at the edge (classify user-agents: human / classic search / AI training / AI search / AI user-action), zero PII by design (hash IPs for bots only, store nothing identifying for humans).
- Automated reports to the owner's channel (Telegram/WhatsApp): which agents read the site, which pages, how often `llms.txt`/`robots.txt` get fetched (that fetch is itself the signal that an agent is evaluating the business).

## Quick self-audit (5 tests, 10 minutes)

```bash
# 1. Is your content readable without JavaScript?
curl -s https://yoursite.com | grep -i "your main headline"

# 2. Are AI crawlers allowed (or accidentally blocked by your CDN/WAF)?
curl -s -A "GPTBot" -o /dev/null -w "%{http_code}\n" https://yoursite.com

# 3. Do you have an llms.txt?
curl -s -o /dev/null -w "%{http_code}\n" https://yoursite.com/llms.txt

# 4. Does your sitemap tell the truth?
curl -s https://yoursite.com/sitemap.xml | grep -c "lastmod"

# 5. Is your structured data valid?
# Paste your URL into https://validator.schema.org
```

Full 12-point acceptance checklist: [checklist.md](./checklist.md).

## Who we are

[Teckel AI](https://teckel-ai.com) is an applied AI consultancy (consulting, implementation, adoption) based in Mexico City, working with mid-market companies ($1M+ USD revenue) in Spanish and English. We build agent-ready websites from $2,500 USD, delivered in weeks, with server-side agent-traffic reporting included. This repo is the public version of the standard we deliver against. Questions: george@teckel-ai.com

*License: CC BY 4.0 — reuse freely with attribution.*
