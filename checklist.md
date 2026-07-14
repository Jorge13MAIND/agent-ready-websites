# Agent-ready acceptance checklist (12 points)

The delivery standard [Teckel AI](https://teckel-ai.com/ai-websites) signs off against. A site is not agent-ready if any point fails.

1. `curl` (no JS engine) to the home and main offer page returns the real copy in the HTML response.
2. `robots.txt`: every bot in [the purpose table](./robots-for-ai-crawlers.md) has the directive the owner actually chose.
3. `curl -A "GPTBot"` (and ChatGPT-User, ClaudeBot, PerplexityBot, OAI-SearchBot) returns 200 — no accidental WAF/CDN block.
4. JSON-LD validates with zero errors (schema.org validator + Google Rich Results Test).
5. `/llms.txt` and `/sitemap.xml` return 200, current content, truthful `lastmod`.
6. Reciprocal `hreflang` confirmed in both directions (if multilingual).
7. Core Web Vitals green on home + main offer page, mobile and desktop.
8. Contact/quote form completable end-to-end with keyboard only; accessibility tree reviewed.
9. A test hit with `curl -A "GPTBot"` appears in the agent-traffic table within minutes.
10. Forcing the report delivers a real message to the owner's Telegram/WhatsApp with that hit reflected.
11. The report endpoint rejects calls without the secret key (401).
12. Human traffic rows contain no user-agent and no raw IP (zero PII by design).
