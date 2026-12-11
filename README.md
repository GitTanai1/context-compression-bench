# Context Compression Bench

**[Open the live application](https://context-compression-bench.vercel.app)**

Context Compression Bench is an interactive research-results explorer for ReCompress, a query-aware context-compression approach. It makes the benchmark record inspectable: answer quality, token budgets, multi-turn crossover behavior, leakage checks, and example compressed contexts.

![Recorded cross-benchmark comparison](media/cross_benchmark.png)

## What you can inspect

- Quality across benchmark tasks and compression baselines.
- Token budgets and the conditions where compression overhead pays for itself.
- Multi-turn crossover: compression cost plus context cost over a conversation.
- Answer-masking and leakage analysis that separates extraction from useful compression.
- Recorded compressed contexts and solver outcomes.

```mermaid
flowchart LR
  D[Recorded benchmark results] --> N[Curated demo data]
  N --> Q[Quality and token views]
  N --> M[Multi-turn crossover]
  N --> L[Leakage and masking audit]
  Q --> UI[Interactive explorer]
  M --> UI
  L --> UI
```

## Stack and repository layout

| Area | Technology | Location |
| --- | --- | --- |
| Explorer | Vite, React, TypeScript | `demo/` |
| Data | Curated benchmark snapshots | `demo/src/data/` |
| Results | Recorded evaluation outputs and figures | `results/` |
| Research code | ReCompress and ReZero experiments | `recompress/`, `rezero/` |
| Hosting | Vercel static deployment | `demo/vercel.json` |

## Run locally

```bash
cd demo
npm ci
npm run dev
```

Create a production build with:

```bash
npm run build
```

## Deployment and data handling

The explorer is a Vercel static site built from `demo/`. It needs no Render backend because the dashboard data is bundled with the client. The live site does not run model inference or submit prompts; it visualizes the committed benchmark snapshot.

Some large research artifacts are intentionally excluded from this repository’s normal Git history. The application uses its curated, versioned demo data rather than claiming to host a production inference service.

## Reading the results responsibly

Compression outcomes depend on the benchmark, model, prompt, retrieval context, and token-accounting method. This tool exposes those comparison surfaces so the trade-offs are inspectable; it is not a general performance guarantee.

## Attribution

Preserve [CITATION.cff](CITATION.cff) for research attribution and the existing license/attribution material in `backend/litmus/experiments/` where applicable to redistributed components.
