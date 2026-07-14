# Sitios Agent-Ready: la guía práctica

> Cómo hacer que tu sitio web sea descubrible, legible, operable y reportado para agentes de IA (ChatGPT, Claude, Perplexity, Gemini), no solo para humanos.

Mantenido por [Teckel AI](https://teckel-ai.com/ai-websites), consultora de IA aplicada en Ciudad de México. Nuestro propio sitio corre este estándar en producción y mide su tráfico de agentes del lado del servidor. English version: [README](./README.md).

## Por qué importa (datos verificados)

- **53% del tráfico web en 2025 fue automatizado**, no humano (Imperva/Thales, 2026).
- **Ningún crawler de IA ejecuta JavaScript** (Vercel + MERJ, 500M+ fetches analizados, 2024). Un sitio React/Vue sin renderizado del lado del servidor es una página en blanco para GPTBot, ClaudeBot y PerplexityBot.
- **Las IAs leen mucho más de lo que refieren:** OpenAI rastrea ~1,091 páginas por visita referida; Anthropic ~38,065 (Cloudflare Radar, jul 2025).
- **El visitante que llega desde búsqueda con IA convierte 4.4x más** que el orgánico clásico (Semrush, 2025).

Tu analítica no ve nada de esto: GA4 y similares requieren que se ejecute JavaScript, y los crawlers nunca lo ejecutan. El negocio pierde un canal entero de demanda sin ninguna señal de que lo está perdiendo.

## El estándar de 4 capas

1. **Descubrible:** robots.txt granular por propósito de bot, sitemap con lastmod veraz, llms.txt honesto, JSON-LD (Organization, Service con Offer, FAQPage).
2. **Legible:** SSR/SSG del contenido crítico (la prueba: `curl` a tu página debe traer el texto), HTML semántico, contenido answer-first (el paper GEO de Princeton midió: citas de expertos ~+40%, estadísticas con fuente ~+25%; el keyword stuffing RESTA).
3. **Operable:** datos estructurados accionables, formularios operables por agentes (labels reales, sin captcha 100% visual), base lista para MCP.
4. **Reportado:** medición server-side del tráfico agéntico (sin PII) y reporte automático al Telegram/WhatsApp del dueño.

## Auto-auditoría en 10 minutos

Las 5 pruebas con `curl` están en el [README en inglés](./README.md#quick-self-audit-5-tests-10-minutes) y el checklist completo de 12 puntos en [checklist.md](./checklist.md).

## Quiénes somos

[Teckel AI](https://teckel-ai.com) es una consultora mexicana de IA aplicada (consultoría, implementación y adopción) para empresas mid-market ($1M+ USD de facturación). Construimos AI Websites desde $2,500 USD, entregados en semanas, con reportería de tráfico agéntico incluida. Contacto: george@teckel-ai.com

*Licencia: CC BY 4.0. Reutiliza libremente con atribución.*
