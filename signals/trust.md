# Trust — signals scored

**The third pillar of Answerability.** *When the engine has multiple candidate pages for a claim, which does it treat as cite-worthy?*

> The page is well-written. The page is well-structured. Analytics show the engine's crawler fetched it. And the engine cites someone else.

This is the pillar where most companies lose, and lose silently. Strong Content and strong Retrieval get a page to the line where the decision is made; **Trust is the decision.**

---

## The two halves of Trust

### Internal evidence — what the page carries about itself
Within the company's control; addable in days. The cheaper half.

| Signal | What it looks for |
|---|---|
| **Named, resolvable authorship** | A byline that resolves to a known entity (LinkedIn, Scholar, ORCID, or consistent organization schema). An author the engine cannot resolve is anonymous for trust purposes. |
| **Disclosed methodology** | A page explaining *how* it reached a claim is more cite-worthy than the bare assertion. The most under-used internal signal in commercial writing. |
| **Inline primary-source citations** | Claims linked to statutes, regulators, peer-reviewed work, or vendor documentation. Engines appear to model trust transitively: a page that cites well tends to be cited; a page asserting numbers without sources tends to be skipped or paraphrased without attribution. |
| **Visible dates** | Publication and last-updated dates in visible HTML *and* schema. Undated underperforms dated-stale, because the engine defaults to not citing when it cannot reason about currency. |
| **Transparent ownership and scope** | Who stands behind the claim, and what it does and does not cover. A page that states its limits is, counter-intuitively, more cite-worthy than one that overclaims — the hedge is itself an evidence signal. |

### External corroboration — what the wider web says about the source
Mostly outside the company's control; accrues over months. The more decisive half. In rough weight order:

| Signal | What it looks for |
|---|---|
| **Knowledge-graph entity** | Wikidata item, Google Knowledge Graph presence, verified business listings. Engines leaning on external corroboration treat a resolvable entity as close to a prerequisite. |
| **Co-occurrence across reputable sources** | Trade press, conference materials, academic citations, regulatory filings. An entity discussed across many authoritative contexts is treated as more cite-worthy than one discussed only on its own domain. |
| **Third-party reviews and aggregators** | G2, Capterra, and the like — reached for heavily on software questions. |
| **Forum and community authority** | Reddit and similar communities are disproportionately represented in some engines' cited sets. |

> Internal evidence makes a page worth trusting. External corroboration makes the source trusted before the page is even read.

---

## Why Trust is the slowest pillar

Retrieval is fixable in days (infrastructure the company controls). Content is fixable in weeks (pages the company owns). Trust is slowest because its decisive half lives in systems the company does *not* control — Wikipedia and Wikidata editors, trade-press editors, conference programs, reviewers. A company can submit a Wikidata entity today; whether it survives and resolves is not its decision. Two consequences: start early and measure patiently, and expect the gap between a strong and a weak competitor to be most durable here.

---

## The manufactured-corroboration caveat

The same mechanism that rewards genuine corroboration also rewards the manufactured kind: a press release syndicated across a dozen local-news and newswire domains reads, to an engine counting sources, like broad independent coverage. In one capture, an engine's cited sources for a cost-segregation ranking were multiple domains all republishing a single PR distribution.

This is grounded in the research: Ding et al. (*Citations and Trust in LLM Generated Responses*, AAAI 2025) found that citations raised users' trust **even when the citations were random**, with trust falling only when users verified. The defensible posture is to earn corroboration that survives verification — real coverage, real reviews, real citations from work that would withstand a reader clicking through. The manufactured kind moves the number in the short run and is exactly what a re-audit, and eventually the engines themselves, are positioned to discount.

---

## Common failure modes

- No Wikidata item for the organization.
- Google Business listing unverified or absent.
- Author pages with no `sameAs` back to LinkedIn, Scholar, or ORCID.
- No external coverage on reputable platforms, leaving the engine with nothing to corroborate.
- Dates in schema but not in visible HTML.
- Page-level claims with no inline citations.

---

## Observed pattern (May 2026)

Across two categories, one firm per category cleared every engine (KBKG in cost segregation, Clio in legal software); the rest were named by one or two engines and missed by the others. Cross-engine consensus tracked **corroboration density** — the firms every engine named were the ones discussed most widely across the most reputable third-party contexts. Yet a Wikidata check found that *even these category leaders* had no resolvable knowledge-graph entity. Where they win, they win on dense third-party co-occurrence, not on the entity graph — which means, in specialty B2B categories, the entity graph is a largely unused trust lever: a correct Wikidata entry, a verified business listing, and consistent `sameAs` wiring remove a hard gate on some engines and disambiguate colliding names.

---

*Mirrors [Note 2026-04 — Trust](https://answerability.ai/insights/trust). Part of [the Answerability Framework](../README.md).*
