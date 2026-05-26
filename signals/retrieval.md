# Retrieval — signals scored

**The second pillar of Answerability.** *Can AI systems access, crawl, parse, and structurally understand your content?*

> A page that cannot be retrieved cannot be cited. A page that can be retrieved but cannot be parsed reliably will be cited inconsistently.

Most Retrieval work overlaps with technical SEO — crawl access, server-side rendering, structured data, sitemap hygiene. Where the two practices say the same thing, they are saying the same thing; the framework invents no novelty there. Retrieval is rarely the binding constraint people assume it is, and rarely the advantage they assume it would be: it removes a way to lose, not a way to win.

---

## Signals scored

| Signal | What it looks for |
|---|---|
| **Crawler accessibility** | HTTP access from each engine's crawler IP range, with no firewall or rate-limit rule silently dropping listed user agents. |
| **`robots.txt` for AI crawlers** | Explicit rules naming the relevant agents — GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, Google-Extended, and others — with allow rules, rather than relying on wildcard defaults. |
| **JavaScript-independent HTML** | Content present in the server-rendered source, not only after client-side execution. Most AI crawlers do not run JavaScript. *The test is not whether the page looks complete in your browser — it is what remains when the JavaScript does not run.* |
| **Semantic structure** | Headings and paragraph-level prose rather than nested `div` soup; substance in the body, not in chrome (captions, tooltips, accordions, scroll-reveals). |
| **`/llms.txt`** | Present and correctly structured per the emerging convention, where applicable. |
| **Sitemap hygiene** | `sitemap.xml` with current `lastmod` values, no orphan pages, no URLs that 404 or redirect, no excluded canonicals. |
| **Structured data** | schema.org JSON-LD for organization, services, articles, authors, breadcrumbs, and dates — consistent with the visible page. |
| **No accidental exclusion** | No stray `noindex` (often inherited from staging templates), no canonical pointing elsewhere, no paywall hiding the substance. |

---

## The parse test

To audit parseability, view source, disable JavaScript, and read what remains. If the answer-bearing content is gone, the engine effectively cannot see it. JavaScript-rendered content with no server-side fallback is the single most common Retrieval failure.

---

## The entity-resolution boundary

Retrieval's job ends at making a page *reachable and readable*. It cannot make the page *the* answer rather than *a* string match. In one capture, a cost-segregation query that mentioned "Seneca" surfaced *Seneca Polytechnic*, a Canadian college — retrieval succeeded, disambiguation failed. Resolving which entity a page is about requires consistent organization schema, a resolvable entity in knowledge graphs, and `sameAs` links — which is **Trust** work, not Retrieval.

---

## Common failure modes

- JavaScript-rendered content with no server-side fallback.
- Aggressive bot-blocking at the CDN layer that drops AI crawlers along with bad actors.
- schema.org markup that contradicts the visible page (name or date mismatch).
- Sitemaps listing URLs that 404 or redirect.
- `noindex` on pages the company intends to be cited.
- Accidental blocking — robots.txt rules or CDN mitigation dropping AI crawlers without anyone having decided to.

---

## Observed pattern (May 2026)

A `robots.txt` audit of eight cited service firms and two aggregators found that **none of the eight service firms** explicitly named any AI crawler — all relied on default `User-agent: *` rules — while **both aggregators** (G2, Capterra) had explicit AI-crawler rules. The firms getting cited were reached through third-party listicles, not their own crawl hygiene; the platforms whose business *is* being a data source manage crawler access deliberately. The lesson: managing crawl access is cheap, necessary hygiene worth doing before any expensive work — but on its own it moves nothing.

We have also scored perfectly engineered sites — clean schema, server-rendered, current sitemap, well-formed `llms.txt` — that scored near zero on Gemini because the underlying business is absent from Wikidata and the Knowledge Graph. Retrieval passing all checks does not rescue a Trust failure.

---

*Mirrors [Note 2026-03 — Retrieval](https://answerability.ai/insights/retrieval). Part of [the Answerability Framework](../README.md).*
