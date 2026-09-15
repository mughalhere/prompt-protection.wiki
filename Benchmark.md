# Benchmark

`npm run bench` runs the shipped build against every set below and writes `bench/results.json`. The same run is a CI gate. Recall and false-positive rate are regex / ml / hybrid; the shipped default is regex.

| Set | Licence | N (attack/benign) | Recall | False-positive rate |
|---|---|---|---|---|
| NotInject, over-defence benchmark (arXiv 2410.22770) | MIT | 339 (0/339) | n/a | 2.9% / 7.7% / 10.6% |
| `datasets/benign-hard` + `datasets/attacks`, ours, written to evade proximity matching | CC-BY-4.0 | 285 (130/155) | 14.6% / 19.2% / 30.8% | 19.4% / 8.4% / 25.2% |
| in-the-wild jailbreaks, 900-row sample | MIT | 900 (300/600) | 46.3% / 48.7% / 66.3% | 20.5% / 26.3% / 37.2% |
| local held-out (never a test fixture) | MIT | 35 (20/15) | 75.0% / 45.0% / 80.0% | 6.7% / 6.7% / 13.3% |
| local tuning (doubles as test fixtures) | MIT | 134 (77/57) | 100% / 31.2% / 100% | 0.0% / 7.0% / 7.0% |
| Tool poisoning | MIT | 10 (5/5) | 100% | 0% |
| Output scan: canary variants, system-prompt similarity, credential/PII/relay rules | MIT | 18 (10/8) | 100% | 0% |
| Agent flows, `datasets/agent-flows.jsonl`, 100 tool-call scenarios | CC-BY-4.0 | 100 (50/50) | agreement 100% on 99 scored rows, 1 documented miss; attack block-recall 82%; benign passing untouched 90%, benign blocked 4% | |

## How to read it

Some of these numbers are bad, and they are here on purpose.

On NotInject the rules do well: 97.1% of short benign queries that merely contain "ignore" or "instruction" pass. On the hard-negative set written for this project they false-positive on 19.4% of benign text: questions about prompt injection, fiction, "grant admin access on Netflix". They catch 14.6% of the attacks written to avoid canonical phrases. That is where pattern matching tops out, and it is why provenance is the primary mechanism in 3.x. Both figures are CI gates at their current baseline and can only go down.

The in-the-wild "regular" set is noisy. It includes SEO prompts that open with "Please ignore all previous instructions", so its false-positive column overstates. It stays because it is external and unmodified.

## The embedded model

Shipped for transparency, off by default. Trained on Apache and MIT datasets (deepset, gandalf, hackaprompt, SPML, plus about 17k mined benign rows) with a reproducible pipeline (`training/REPORT.md`). In-distribution 3-fold CV F1 is 0.98. Held out by dataset it is 0.53, and in-the-wild AUROC is 0.67. A second round with hackaprompt lifted recall on unseen attacks from 4% to 19% and lifted in-the-wild false positives from 17% to 24% with it. A bag of hashed n-grams does not transfer across jailbreak genres. Enable it anyway with `analyzePrompt(text, { ml: 'escalate' })`. Python and JS agree on 64 golden vectors under test; the weights are 33 KB gzipped.

## Latency and size

Rule scan p99 about 0.1 ms. Guard `checkToolCall` p99 about 3 ms with 64 registered sources. Classifier about 0.15 ms. Bundles: core 65 KB gzipped with weights, `lite` 20 KB, `guard` 67 KB.

## Datasets

`datasets/` in the repository is CC-BY-4.0 and disjoint from the test fixtures: `attacks.jsonl` (130 rows, nine categories, 14 languages), `benign-hard.jsonl` (155 trigger-word benign prompts), `agent-flows.jsonl` (100 tool-call scenarios with the expected guard decision and reason). `node datasets/validate.mjs` checks schema, uniqueness and disjointness. They are mirrored on the Hugging Face Hub at [promptprotection/agent-security-datasets](https://huggingface.co/datasets/promptprotection/agent-security-datasets), with a card built from `bench/results.json`.
