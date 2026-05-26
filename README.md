# The Answerability Framework

**A public specification for measuring how AI search systems retrieve, trust, and cite a company across buyer-intent queries.**

This repository documents the *method*, not a product. It is maintained by [Answerability](https://answerability.ai), an independent research practice. The proprietary parts of an engagement — the standing 60-prompt audit sets, client data, scoring calibration — are not published here. The conceptual framework is, because a method you cannot inspect is not a method.

---

## The problem the framework measures

When a buyer asks ChatGPT, Claude, Gemini, Perplexity, or Grok a question like *"best cost segregation firm for commercial real estate investors,"* the engine names a few companies and omits the rest. Across five engines, the lists rarely agree — in observed captures, typically one provider per category clears every engine and the others appear on one or two.

**Answerability** is the composite name for a company's ability to be retrieved, trusted, and used as the answer to a buyer's question. It is measured across three independent pillars.

---

## The three pillars

Each pillar is scored on a 0–100 scale. They are independent: an intervention on one does not predictably move the others, and a page can score high on two and remain uncited because the third fails.

### Content — *do you have content that answers what buyers actually ask, in a form an engine can lift?*
Coverage of the real buyer-question universe, and whether the answers are shaped so an engine can extract them: direct answers in the first 40–60 words, self-contained ~134–167-word passages, canonical "X is…" definitions, question-format headings, tables for comparison, consistent terminology.

### Retrieval — *can AI systems access, crawl, parse, and structurally understand your content?*
HTTP accessibility to each engine's crawler, explicit `robots.txt` rules for AI user agents, HTML that survives a parser with JavaScript disabled, correct `/llms.txt`, sitemap hygiene, and schema.org structured data. Largely overlaps with technical SEO — where it does, it does.

### Trust — *when the engine has several candidate sources, which does it treat as cite-worthy?*
Two halves. **Internal evidence** the page carries about itself (resolvable authorship, disclosed methodology, inline primary-source citations, visible dates) — fixable in days. **External corroboration** the wider web provides (knowledge-graph entity, trade-press coverage, third-party reviews, co-occurrence across reputable contexts) — accrues over months, and is the more decisive half.

---

## The composite

> A company's Answerability is constrained by its **weakest pillar, not its average**, because a citation requires Content *and* Retrieval *and* Trust at once.

A perfectly answer-shaped page (Content 92) that every engine can crawl (Retrieval 86) but that no independent source corroborates (Trust 41) has an effective Answerability near 41. The strength above the binding pillar is inert until the binding pillar rises. This is why the composite is reported as three numbers, not one — the work order depends on *which* pillar binds.

```
Answerability ≈ binding constraint( Content, Retrieval, Trust )

  Content   ████████████████░░░░  92
  Retrieval ███████████████░░░░░  86
  Trust     ███████░░░░░░░░░░░░░  41  ← binds → effective ceiling
```

---

## What's in this repository

| File | Contents |
|---|---|
| [`SPECIFICATION.md`](SPECIFICATION.md) | The full framework: definitions, the scoring model, the binding-constraint logic, and what the method does and does not claim. |
| [`signals/content.md`](signals/content.md) | The signals scored under the Content pillar, with failure modes. |
| [`signals/retrieval.md`](signals/retrieval.md) | The signals scored under the Retrieval pillar, with failure modes. |
| [`signals/trust.md`](signals/trust.md) | The signals scored under the Trust pillar, with failure modes. |
| [`CITATION.cff`](CITATION.cff) | How to cite this framework. |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 — reuse freely, with attribution. |

---

## Relationship to "GEO" and "AEO"

Generative Engine Optimization (GEO) is the operational practice of being cited *inside* a generated AI answer rather than appearing in a ranked list of links. Answerability is the measurement framework underneath that practice: GEO is the work, Answerability is the score the work moves. We prefer "generative engine" over "answer engine" because it names the engine class rather than the surface artifact — the locus of work is the page the engine reads, not the answer it emits.

## What this framework is not

- **Not a causal theory.** It reports observed co-occurrence within a bounded sample, not declared ranking weights.
- **Not stationary.** Engine behavior changes materially on short timescales; any reading is point-in-time.
- **Not a replacement for SEO.** The Retrieval pillar overlaps with technical SEO and does not supersede it.
- **Not a guarantee.** No honest practice can promise a citation.

---

*Maintained by [Answerability](https://answerability.ai). The full versioned protocol lives at [answerability.ai/methodology](https://answerability.ai/methodology/); the framework's formalization and the per-pillar working papers are at [answerability.ai/insights](https://answerability.ai/insights/). Corrections welcome via issues.*
