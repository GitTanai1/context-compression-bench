# Context Compression Bench

> Explore the evidence behind context compression—not just the headline compression ratio.

Context Compression Bench is an interactive research-results explorer for ReCompress, a query-aware context-compression approach. It makes the benchmark record legible: answer quality, token budgets, multi-turn crossover behavior, leakage checks, and the original compressed examples.

## What you can inspect

- Quality across question-answering benchmarks and compression baselines.
- Token budgets and the conditions where compression pays for itself.
- Multi-turn crossover: total context plus compression overhead over a conversation.
- Answer-masking and leakage analysis that distinguish extraction from useful compression.
- Individual compressed contexts and solver outcomes drawn from the recorded result set.

Context Compression Bench is a static research interface. It does not host a model, submit prompts, or run inference in production.

## Structure

- `demo/` — Vite + React application deployed to Vercel.
- `demo/src/data/` — curated benchmark snapshots consumed by the interface.
- `results/` — recorded evaluation outputs and derived figures.
- `recompress/` and `rezero/` — research and experiment code supporting the broader project.

## Run the explorer

```bash
cd demo
npm ci
npm run dev
```

Create a production build with:

```bash
npm run build
```

## Deploy

Deploy the `demo/` directory to Vercel. Its `vercel.json` installs from the lockfile, builds the Vite application, and publishes `dist` with a single-page-app fallback.

No Render backend is required for Context Compression Bench because all dashboard data is packaged with the client.

## Reading the results responsibly

Compression claims depend on benchmark, model, prompt, retrieval context, and token-accounting assumptions. Context Compression Bench exposes the comparison and audit views so those trade-offs are visible; it should not be treated as a general performance guarantee.
