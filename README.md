# RAG Series Step 10 — Evals and Tracing (RAG-Specific Parts)

General evaluation, tracing and guardrails are already taught in the core
path. This step does not recreate them. It references them and adds only
what is new for RAG. Owner: Nitin Sethi, Unwrapping AI. Pure English,
original material, built locally; nothing published.

## Start here

1. `lessons/00-start-here-reference-map.md` — exactly which existing
   lessons to reuse, and the four new lessons in this step.
2. Four new lessons: RAG golden set, retrieval metrics in depth, RAG
   failure taxonomy, freshness and drift monitoring.

## Build

A dependency-free RAG evaluation harness over a synthetic corpus and an
18-question golden set with four slices (answerable, unanswerable,
permission-restricted, stale-doc). It computes hit@k, MRR and nDCG,
citation accuracy and abstention correctness overall and per slice,
classifies seeded failures into the five-stage taxonomy, checks index
freshness by hash and version, measures query drift between two
synthetic windows, summarises feedback by slice, saves a per-question
trace for every golden question, and runs a regression gate against a
deliberately worse candidate.

```bash
python3 -m unittest discover -s tests -v   # 22 tests
python3 src/evaluate.py                    # writes outputs/metrics.json
```

## Measured results (synthetic, from the real run)

Baseline overall: hit@1 0.75, hit@3 0.75, MRR 0.75, nDCG@3 0.7066,
citation accuracy 0.8182, abstention correctness 0.9444, permission
leaks 0. Slices explain the headline: answerable hit@3 0.9 (one
deliberate paraphrase miss), stale-doc 0.0 on every retrieval metric
(the labelled v2 chunks are not indexed), unanswerable and
permission-restricted abstention correctness 1.0.

Taxonomy counts over 12 seeded failures: parsing 2, chunking 2, search
3, ranking 2, generation 3. Freshness: 15 source documents, 2 stale,
1 missing, stale rate 0.2 (alert above 0.05). Drift between the two
synthetic query windows: total variation distance 0.6923 (alert above
0.30). Feedback: 20 responses, negative rate 0.3, with stale-doc at 0.8.

Regression gate: baseline against itself passes; baseline against the
seeded-worse candidate (overlap threshold raised far too strict plus
inverted ranking) fails with four explicit reasons — hit@3 0.75 to
0.4167, MRR 0.75 to 0.4167, nDCG@3 0.7066 to 0.3732, abstention
correctness 0.9444 to 0.6667. See `outputs/metrics.json` for the exact
numbers and every per-question trace.

## Honest limits

- Keyword-overlap retrieval and extractive answering: scores measure the
  harness wiring, not production RAG quality.
- 18 synthetic golden questions cannot estimate real-world quality; they
  exist so every metric is checkable by hand.
- Drift is one vocabulary-distance number over two tiny synthetic
  windows; production monitoring needs volume, slice and outcome
  signals too.
- Taxonomy cases are seeded signal patterns, not failures observed from
  a real parser, chunker or model.
