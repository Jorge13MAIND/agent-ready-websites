# robots.txt for AI crawlers: the purpose table

Each AI provider separates **training**, **search indexing**, and **live user action** into different bots. Blocking one does not block the others. Common mistake: blocking GPTBot thinking it removes you from ChatGPT — ChatGPT Search uses OAI-SearchBot, a different bot.

| Bot | Purpose | Typical policy for a services business |
|---|---|---|
| GPTBot | Training (OpenAI) | Your call |
| OAI-SearchBot | Appear in ChatGPT Search | Allow |
| ChatGPT-User | Live agent acting for a user | Allow |
| ClaudeBot / anthropic-ai | Training (Anthropic) | Your call |
| Claude-SearchBot | Claude search quality | Allow |
| Claude-User | Live agent acting for a user | Allow |
| PerplexityBot | Perplexity answer index | Allow |
| Perplexity-User | Live agent acting for a user | Allow |
| Google-Extended | Gemini training/grounding | Your call (does NOT affect AI Overviews, which run on regular Googlebot) |
| Bytespider (ByteDance) | Training | Your call |
| CCBot (Common Crawl) | Base dataset for many models | Your call |
| meta-externalagent | Training (Meta) | Your call |
| Googlebot, Bingbot, Applebot, DuckDuckBot | Classic search | Allow |

Honesty notes:
- For user-action bots (ChatGPT-User, Perplexity-User), OpenAI documents that robots.txt rules "may not apply" since the request is user-initiated. robots.txt is a statement of intent, not a lock.
- A services business usually lives off being cited, not off licensing content: blocking training protects little and reduces your odds of being recommended. Large proprietary catalogs and premium editorial are a different conversation.
- Check your CDN: Cloudflare blocks AI crawlers **by default** on new domains since July 2025. Audit for accidental blocks nobody chose.

Reference implementation: [teckel-ai.com/robots.txt](https://teckel-ai.com/robots.txt)
