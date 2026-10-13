# FAQ

**Does it work with LangChain / the OpenAI SDK / the Anthropic SDK / Vercel AI SDK?**
Yes. It operates on plain strings and `{ role, content }[]` arrays, so it sits in front of any client. There's a first-class Vercel AI SDK middleware ([[Agentic AI and MCP]]); for others, call `verifyPrompt`/`analyzePrompt` on the user text before you build the request.

**How is it different from an LLM-based classifier (Lakera, an LLM Guard model)?**
Those reason about intent and catch novel, semantically-rephrased attacks that regex cannot. prompt-protection runs in-process in under a millisecond, calls nothing, sends nothing off-box, and has zero dependencies. They're complementary: use this as a cheap deterministic first layer and escalate only the survivors to a model (the Claude/OpenAI adapters do exactly that; the local verdict always wins).

**What's the performance cost?**
Sub-millisecond for typical prompt sizes (p50 ≈ 0.02 ms, measured after a warm-up pass). Rule regexes are compiled once and cached. Safe to run synchronously on every request. Inputs are capped at `maxInputLength` (default 100k chars) before scoring to bound worst-case regex work.

**Can it catch every attack?**
No, and nothing can. Two different limits apply. The rules cover known attack shapes and obfuscation well (97.1% of NotInject's trigger-word benign queries pass, 100% of the tuning corpus is caught) but novel phrasing walks past them: 14.6% recall on the attacks written to avoid canonical phrases, and 19.4% false positives on hard benign text. That is why the [[Tool-Call Guard]] is the primary mechanism in 3.x: it does not classify text, it tracks where data came from and stops it reaching a sink. The guard has its own limits, listed on its page with the dataset rows that show them. Treat the library as one layer next to least-privilege tool access and human approval for consequential actions.

**Does it send my prompts anywhere?**
No. The core is fully offline. The only network calls are the *optional* Claude/OpenAI adapters, which you wire in explicitly and which are off by default.

**Does it run in the browser / at the edge?**
Yes: no Node built-ins, no bundler required. The live demo is the library running client-side. Works in Cloudflare Workers and other edge runtimes.

**What about false positives?**
Tunable. Use `flagThreshold` for a review band that logs without blocking, raise `threshold` for developer-facing tools, and exclude known-good phrases with `allowlistPatterns` / `allowlistRuleIds`.

**Is it really zero-dependency?**
The base install declares zero runtime dependencies. Framework integrations (Express, React, MCP, Vercel, Claude, OpenAI) are separate subpaths with *optional* peer dependencies, you only pull an SDK if you import that subpath. See the matrix in [[Framework Integrations]].

**How do I report a false positive or request a rule?**
Open an issue in the repository with the input and the `analyzePrompt()` output. Corpus additions and rules are welcome via PR, see CONTRIBUTING.md.

**What changed in 4.2?**
Static structure for the guard, all additive: tool pinning (`guard.pin` / `guard.lock` / `guard.verify`, a lock digests each tool's name, description, schema and annotations, so an unlisted tool is `tool-unpinned` and a redefined one `tool-drift`), MCP annotations honoured under a lock (`readOnlyHint` makes a non-sink; an unannotated, unplaceable tool becomes the `unknown` sink unless you opt out), budgets per turn, per tool, identical repeats, sub-agent depth and cost (`budget-exceeded`), and `createBoundary` on `/spotlight`, which moved to the stable tier. Fifteen more multi-step dataset rows and three bench gates cover them. The release also carried five dependency bumps (one critical, two high) and a benchmark fix that made the latency gate measure the code rather than the CI runner.

**What changed in 4.0 and 4.1?**
4.0 is a surface cut, not a behaviour change: the root entry exports only the stable tier, engine plumbing moved to `prompt-protection/internal`, result unions became open so additions are not breaking, and `docs/API_STABILITY.md` names the tiers and the release cadence (majors at least six months apart, with a migration document). 4.1 is additive to the guard: canonical JSON (RFC 8785) and digests, stable reason codes on every decision, memory lineage (`memoryRead`, `derive`), sub-agent handoffs (`fork`, `handoff`, `absorb`), approval integrity (`approvalCard`, `confirm`), split-identifier detection, two new rules closing the documented `af-037` miss, and a numbered conformance suite (`docs/CONFORMANCE.md`). 4.0 verdicts on the original 100 agent-flow rows are unchanged and gated.

**What changed in 3.0 and 3.1?**
3.0 added the [[Tool-Call Guard]], spotlighting, canaries, the embedded classifier, the published datasets and a multi-set benchmark. 3.1 made it production-grade: fail-closed semantics, every regex fuzzed for ReDoS, [[ATR Interop]], a Vercel GuardrailProvider that composes with OPA, an audit log and OpenTelemetry bridge, Bun/Deno/edge proofs in CI, a threat model and an SBOM on every release. Rule semantics did not change; 29 patterns were rewritten to linear time.

**Why is the ML classifier off by default?**
Because it does not generalise. In-distribution F1 is 0.98, held out by dataset it is 0.53, and it raised false positives on the in-the-wild set when we fed it more attacks. Shipping it on would block real traffic to catch attacks it mostly does not catch. It is there so the pipeline is reproducible and the numbers are visible. Enable with `{ ml: 'escalate' }` if you have measured it on your own traffic.

**What happens if the library itself throws?**
The verdict is `block` with a synthetic `internal-error` match and `result.error` set. Set `failMode: 'open'` to let input through instead; the error is still reported. See [[Security Posture]].

**Does the guard replace tool permissions and human approval?**
No. It is a policy layer that catches data flows it can see. Least-privilege tool scopes and a human approval step on consequential actions are still the controls that matter most; the guard's `confirm` verdict is designed to feed that approval step.
