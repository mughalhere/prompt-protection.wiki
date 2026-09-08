# prompt-protection

**Prompt injection detection and LLM firewall for Node.js and browsers.** Block prompt injection, jailbreaks, data exfiltration, system-prompt leaks, and MCP tool poisoning before they reach your model — and scan the model's output on the way back.

Runs fully **in-process**: no API call, no network round-trip, no prompt text leaving your infrastructure. **Zero runtime dependencies**, TypeScript-first, works client-side and at the edge.

- **npm:** `npm install prompt-protection`
- **Live demo & docs:** https://mughalhere.github.io/prompt-protection/
- **Repository:** https://github.com/mughalhere/prompt-protection

## Why it exists

An LLM has no privilege boundary inside its context — your system prompt and a hostile user string are the same tokens with the same authority. You cannot close that hole from inside the prompt; defence has to happen in your code, around the model call. prompt-protection is that layer: deterministic, fast, and private.

## At a glance (v2.0.1)

- **126 detection rules** — 106 input across 8 threat categories + 20 output rules
- **Measured, split honestly**: **75.0% catch rate / 93.8% precision / 6.7% FP on the held-out set** — the only corpus items never used as test fixtures. Combined (incl. the 134 that double as fixtures): 94.8% / 98.9% / 1.4% ([[Benchmark]])
- **Three-way verdicts** — `allow` / `flag` / `block`, so medium-confidence hits are logged, not thrown at users
- **Obfuscation-resistant** — defeats homoglyphs, zero-width chars, bidi overrides, nested base64/URL encoding
- **Agentic-ready** — tool-poisoning detection, an MCP server, and a Vercel AI SDK adapter ([[Agentic AI and MCP]])
- **Framework hooks** — Express, Next.js, React, plus optional Claude/OpenAI second-opinion adapters ([[Framework Integrations]])

## Start here

- [[Getting Started]] — install and the first three functions
- [[API Reference]] — every exported function and option
- [[Threat Categories]] — what each category detects
- [[Agentic AI and MCP]] — tool poisoning, the MCP server, Vercel middleware
- [[Framework Integrations]] — Express / Next.js / React / AI adapters
- [[Benchmark]] — the numbers and how they're measured
- [[FAQ]]

## Honest scope

Pattern-based. Strong on known attack shapes and obfuscation; a novel, semantically-paraphrased attack can pass. Use it as one layer alongside least-privilege tool access, human approval for consequential actions, and output scanning — not as a silver bullet.

MIT licensed. Node.js ≥ 20 and modern browsers.
