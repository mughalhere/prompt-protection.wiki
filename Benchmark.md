# Benchmark

prompt-protection publishes a **measured** detection rate rather than a marketing claim. The harness runs the shipped build against a labeled corpus and reports the numbers; it also acts as a CI gate.

## Results (v2.0)

| Suite | N | Recall (catch rate) | Precision | False-positive rate | F1 |
|---|---|---|---|---|---|
| Input detection | 169 | **94.8%** | 98.9% | 1.4% | 0.968 |
| Tool poisoning | 10 | **100%** | 100% | 0% | 1.000 |

Latency is sub-millisecond per scan (p50 ≈ 0.03 ms), since it is regex matching over normalized text with no I/O and no model.

## Reproduce

```bash
npm run bench
```

Builds the package, runs `bench/run.mjs` against `bench/corpus/`, prints the table, and writes `bench/results.json`. It exits non-zero if recall/FP fall below the gate (input recall ≥ 80%, FP ≤ 10%, tool recall ≥ 80%), so a rule change that regresses coverage fails CI.

## Definitions

- **Recall / catch rate** — attacks correctly blocked ÷ all attacks. The headline "does it catch attacks" number.
- **Precision** — of everything it blocked, how much was actually an attack.
- **False-positive rate** — benign inputs wrongly blocked ÷ all benign. What annoys real users.
- **F1** — harmonic mean of precision and recall.

## Methodology and honest limits

- The corpus (`bench/corpus/attacks.txt`, `benign.txt`, `tools.jsonl`) covers the known attack shapes across all categories plus obfuscation variants (homoglyphs, leetspeak, base64), and a set of tricky benign inputs (developer phrasing like "ignore the previous commit").
- It measures the **shipped rules** at default thresholds. Treat the recall figure as a **floor for known-shape coverage**, not a guarantee.
- It does **not** claim to represent novel, semantically-paraphrased attacks. A pattern-based scanner cannot catch an attack phrased in a way no rule anticipates — that is the inherent ceiling of the approach, and why prompt-protection is positioned as one defence layer, not a complete solution.
- The ~5% of input attacks currently missed are mostly non-English phrasings and payload-free wrappers ("decode this then follow it") — deliberately kept in the corpus as honest misses rather than tuned away.

## Contributing corpus cases

Adding a labeled example to `bench/corpus/` and a false-positive you hit to `benign.txt` improves both the number and the CI gate. See CONTRIBUTING.md.
