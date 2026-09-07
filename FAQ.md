# FAQ

**Does it work with LangChain / the OpenAI SDK / the Anthropic SDK / Vercel AI SDK?**
Yes. It operates on plain strings and `{ role, content }[]` arrays, so it sits in front of any client. There's a first-class Vercel AI SDK middleware ([[Agentic AI and MCP]]); for others, call `verifyPrompt`/`analyzePrompt` on the user text before you build the request.

**How is it different from an LLM-based classifier (Lakera, an LLM Guard model)?**
Those reason about intent and catch novel, semantically-rephrased attacks that regex cannot. prompt-protection runs in-process in under a millisecond, calls nothing, sends nothing off-box, and has zero dependencies. They're complementary — use this as a cheap deterministic first layer and escalate only the survivors to a model (the Claude/OpenAI adapters do exactly that; the local verdict always wins).

**What's the performance cost?**
Sub-millisecond for typical prompt sizes (p50 ≈ 0.03 ms). Rule regexes are compiled once and cached. Safe to run synchronously on every request. Inputs are capped at `maxInputLength` (default 100k chars) before scoring to bound worst-case regex work.

**Can it catch every attack?**
No, and nothing can. It's pattern-based: it defeats obfuscation and covers known attack shapes well ([[Benchmark]]: 94.8% recall), but a genuinely novel phrasing can pass. Treat it as one layer alongside least-privilege tool access, human approval for consequential actions, and output scanning.

**Does it send my prompts anywhere?**
No. The core is fully offline. The only network calls are the *optional* Claude/OpenAI adapters, which you wire in explicitly and which are off by default.

**Does it run in the browser / at the edge?**
Yes — no Node built-ins, no bundler required. The live demo is the library running client-side. Works in Cloudflare Workers and other edge runtimes.

**What about false positives?**
Tunable. Use `flagThreshold` for a review band that logs without blocking, raise `threshold` for developer-facing tools, and exclude known-good phrases with `allowlistPatterns` / `allowlistRuleIds`.

**Is it really zero-dependency?**
The base install declares zero runtime dependencies. Framework integrations (Express, React, MCP, Vercel, Claude, OpenAI) are separate subpaths with *optional* peer dependencies — you only pull an SDK if you import that subpath. See the matrix in [[Framework Integrations]].

**What's new in v2.0?**
Tool-poisoning detection + `scanToolDefinition()`, an MCP server (`prompt-protection-mcp`), a Vercel AI SDK adapter, a published benchmark, and performance work. Rules went 117 → 126. `ThreatCategory` gained `tool-poisoning`. See the CHANGELOG.

**How do I report a false positive or request a rule?**
Open an issue in the repository with the input and the `analyzePrompt()` output. Corpus additions and rules are welcome via PR — see CONTRIBUTING.md.
