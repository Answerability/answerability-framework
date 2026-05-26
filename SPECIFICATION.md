# The Answerability Framework — Specification

**Version 1.0 · 2026-05 · maintained by [Answerability](https://answerability.ai)**

This document specifies how Answerability defines and scores a company's standing in AI search systems. It mirrors the conceptual framework published at [answerability.ai/insights](https://answerability.ai/insights/) and the protocol at [answerability.ai/methodology](https://answerability.ai/methodology/). It is versioned because the systems it describes are non-stationary.

---

## 1. Definitions

**AI search system / engine.** A web-grounded large-language-model interface that answers a user's question by retrieving and synthesizing sources, then citing some of them. The five tracked here are ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Perplexity (Perplexity AI), and Grok (xAI).

**Buyer-intent query.** The actual sentence a buyer types into an engine to get an answer — not a keyword. *"Which cost segregation firm is best for a $4M apartment complex?"* is a buyer-intent query; *"cost segregation firm"* is a keyword. The two phrasings diverge, and the conversational, situated phrasing is what engines answer.

**Citation.** An engine naming a company, or linking a company's URL, inside a generated answer to a buyer-intent query.

**Answerability.** The composite measure of a company's ability to be retrieved, trusted, and used as the answer to a buyer's question. Scored as a function of three pillars.

---

## 2. The three pillars

Each pillar is scored independently on a **0–100** scale, calibrated against citation patterns observed in a capture window. The pillars are independent in two senses:

- **Technical independence.** An intervention that raises one pillar does not predictably raise the others. Fixing crawl access (Retrieval) does nothing for whether the wider web corroborates the source (Trust).
- **Operational independence.** A page can score high on two pillars and remain uncited because the third fails. Each pillar can be the sole reason a page is not cited.

### 2.1 Content — *answer-shaped coverage of real buyer questions*

Whether answer-bearing content exists for the questions buyers actually ask, **and** whether it is shaped so an engine can lift it. The signals are specified in [`signals/content.md`](signals/content.md). In summary:

- Coverage of the buyer-question universe (a question with no answer-bearing content cannot be cited).
- Direct answers in the first 40–60 words of a section.
- Self-contained passages of roughly 134–167 words that survive as standalone quotes.
- Canonical "X is…" definitions over hedged narrative.
- Question-format headings that mirror buyer queries.
- Tables and lists for comparative or step-wise information.
- Consistent terminology — one noun per concept.

Content has two distinct failure modes: a **coverage gap** (no page answers the question; solved by writing) and a **shape gap** (the answer exists but is buried in narrative prose; solved by rewriting). The shape gap is the most common and the least visible, because the company can point to the page and claim it is covered.

### 2.2 Retrieval — *machine access and parseability*

Whether engines can reach, fetch, parse, and structurally understand the content. Signals are specified in [`signals/retrieval.md`](signals/retrieval.md). In summary:

- HTTP accessibility from each engine's crawler with no firewall/rate-limit blocking listed user agents.
- `robots.txt` that explicitly addresses AI crawlers (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, Google-Extended, and others) with allow rules rather than relying on wildcard defaults.
- HTML that survives a parser with JavaScript disabled — most AI crawlers do not execute JavaScript, so content that requires execution is effectively invisible.
- Correct `/llms.txt` where applicable.
- Sitemap hygiene: current `lastmod`, no orphans, no excluded canonicals.
- schema.org JSON-LD describing the organization, services, articles, authors, breadcrumbs, and dates.

Most Retrieval work overlaps with technical SEO. Where the two practices say the same thing, they are saying the same thing; the framework invents no novelty there. Crawl access is rarely the binding constraint people assume, and rarely the advantage they assume it would be — it removes a way to lose, nothing more.

### 2.3 Trust — *cite-worthiness when sources compete*

When an engine has several candidate pages for a claim, which it treats as cite-worthy. Signals are specified in [`signals/trust.md`](signals/trust.md). Trust has two halves:

- **Internal evidence** — what a page carries about itself: a named, resolvable author; disclosed methodology; inline citations to primary sources; visible publication and update dates; transparent ownership and scope. Within the company's control; addable in days.
- **External corroboration** — what the wider web says about the source independent of the page: a knowledge-graph entity (Wikidata, Google Knowledge Graph), trade-press coverage, third-party reviews, co-occurrence across reputable contexts. Mostly outside the company's control; accrues over months; the more decisive half.

> Internal evidence makes a page worth trusting. External corroboration makes the source trusted before the page is even read.

Trust is the pillar where most companies lose, and lose silently: the page is well-written, well-structured, and fetched by the crawler — and the engine cites someone else.

---

## 3. The scoring model

### 3.1 Per-URL scoring

Scoring is performed **per cited URL**, not per domain, and **per engine**, not pooled. Engines diverge sharply on the same prompt, and that divergence is the most operationally important pattern in the data; a single per-domain score would smooth over exactly what matters.

### 3.2 The composite is a binding constraint

The three pillar scores roll up into a composite Answerability score that is governed by the **weakest pillar, not the average**:

```
Answerability( url ) ≈ binding_constraint( Content, Retrieval, Trust )
```

The rationale is mechanical, not stylistic: a citation requires that answer-shaped content *exist* (Content), that the engine can *reach and read* it (Retrieval), and that the engine *trusts* it enough to name it (Trust). Failing any one is sufficient to prevent citation. A weighted average would reward a page for strength on pillars that cannot compensate for the one that is actually blocking it.

**Worked example.** Two pages from one illustrative firm:

| URL | Content | Retrieval | Trust | Binds | Effective |
|---|---|---|---|---|---|
| `/services/overview` | 92 | 86 | **41** | Trust | ~41 |
| `/insights/2026-buyers-guide` | 78 | **44** | 80 | Retrieval | ~44 |

The first page is strong and crawlable but uncorroborated — engines read it and cite someone else. The second is authoritative and well-corroborated but JavaScript-rendered and blocks GPTBot — most engines never parse it. *An engine cannot cite what it cannot fetch, and will not cite what it does not trust.* The two pages need opposite work orders despite similar composites.

### 3.3 Calibration

Pillar scores are calibrated against citation patterns observed in the capture window, not assigned against a fixed checklist. The rubric extends the information-retrieval evaluation tradition (TREC, 1992–) to LLM-mediated answers, and is designed against a documented failure mode: Ding et al. (*Citations and Trust in LLM Generated Responses*, AAAI 2025) find that citations raise a reader's trust even when the citations are random, and that trust falls only on verification. The Trust rubric therefore scores whether corroboration is **independent and primary**, not merely abundant — because abundance is the part that can be manufactured.

---

## 4. The protocol (summary)

The framework is applied through a fixed, versioned protocol. Full detail at [answerability.ai/methodology](https://answerability.ai/methodology/).

1. **Prompt set** — ~60 buyer-intent prompts built from 4–6 buyer archetypes, spread across decision stages (awareness, comparison, risk, pricing, fit, post-purchase). No keyword tools; archetypes draw on stated ICP, sales-call language, and the vocabulary buyers use in adjacent communities.
2. **Capture** — each prompt issued to five engines through web-grounded interfaces within a 21-day window (≈300 observations). For each answer, recorded verbatim: cited URLs, named competitors, whether the sponsor was cited or absent, the full answer text, and any disclosed reasoning.
3. **Scoring** — every cited URL scored across Content, Retrieval, Trust (0–100), rolled into the composite via the binding-constraint rule.
4. **Report** — a written intelligence dossier: executive finding, per-engine citation landscape, URL-level scores ranked by expected lift against effort, scoped work orders, a sequenced 30-day roadmap.
5. **Re-audit** — at day 90, the *same* prompt set is re-run and the delta reported per pillar and per engine. The same set, not a fresh one — re-running a new set against a moving target measures the noise floor of prompt selection, not the impact of the work.

---

## 5. What the method claims and does not claim

| It claims | It does not claim |
|---|---|
| Observed co-occurrence within a bounded sample | Causation, or any engine's declared ranking weights |
| A point-in-time reading, compared at day 90 | A stable measurement — engines are non-stationary |
| Overlap with technical SEO on the Retrieval pillar | That it replaces SEO, or that SEO replaces it |
| A defensible artifact and a sequenced roadmap | A guarantee of citation |
| Per-engine findings, because divergence matters | That engines will converge on one retrieval-and-citation logic |

---

## 6. Versioning

This specification carries a version because the systems it describes change, sometimes materially, quarter to quarter. A specification that described engine behavior in one cycle will need revision by the next; pretending otherwise would be dishonest. Revisions are made in the open. The day-90 re-audit exists for the same reason: the method assumes its own findings have a half-life.

---

*Specification v1.0. Mirrors the framework published at answerability.ai. Licensed CC BY 4.0 — see [`LICENSE`](LICENSE). Cite via [`CITATION.cff`](CITATION.cff). Corrections welcome via issues.*
