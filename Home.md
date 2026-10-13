# prompt-protection

**Agent security runtime for Node.js and browsers.** A provenance-tracked tool-call guard, spotlighting, fuzzy canaries, and rules + embedded-ML detection for prompt injection. In-process, zero runtime dependencies, with the benchmark numbers published whether or not they flatter the library.

- **npm:** `npm install prompt-protection`
- **Live demo and docs:** https://mughalhere.github.io/prompt-protection/
- **Repository:** https://github.com/mughalhere/prompt-protection

## Why it exists

An LLM has no privilege boundary inside its context. Your system prompt and a hostile string inside a tool result are the same tokens with the same authority. You cannot close that hole from inside the prompt, so the defence has to live in your code, around the model call. In an agent the thing to defend is the tool call: the URL lifted from an email that lands in an outbound request, the attendee address that becomes a `send_email` recipient, the README payload that reaches `exec`. prompt-protection tracks where data came from and refuses to let untrusted data reach a dangerous sink. It is a policy layer inside your process, not an isolation boundary.

## At a glance (v4.2.0)

- Three API tiers since 4.0: the root entry is the stable tier only, engine plumbing moved to `prompt-protection/internal`, previews are marked. See [[API Reference]].
- [[Tool-Call Guard]]: label tool results untrusted, trust what the user named, check every proposed call against sink policies. Works with `wrapTools`, the Vercel AI SDK `toolApproval` hook, and a GuardrailProvider composition with `@ai-sdk/policy-opa`. Since 4.1 taint survives agent memory (`memoryRead`, lineage labels), sub-agent handoffs (`fork` / `handoff`) and human approvals (`approvalCard` / `confirm`, the approved arguments are the ones that run), destinations split across arguments still correlate, and every decision carries stable reason codes. Since 4.2 tool definitions can be pinned (`pin` / `lock`: an unlisted or redefined tool is refused), MCP annotations are honoured under a lock, and budgets bound calls per turn, per tool, identical repeats, sub-agent depth and cost.
- Spotlighting and canaries: mark untrusted spans (`createBoundary` gives one marker and one system-prompt sentence for every tool result; `/spotlight` is stable tier since 4.2); detect system-prompt leaks in exact, spaced, base64, hex, reversed and partial forms. See [[Agentic AI and MCP]].
- Detection: 106 input rules, 21 output rules, 9 tool-poisoning rules, and an embedded 33 KB classifier that is **off by default** because it does not generalise across jailbreak genres. The numbers are in [[Benchmark]].
- [[ATR Interop]]: loads Agent Threat Rules packs, emits the ATR ScanResult, carries OWASP LLM 2025 and MITRE ATLAS ids.
- [[Security Posture]]: fails closed, 149 regexes fuzzed for ReDoS in CI, no network calls, SBOM on every release, runs in Bun, Deno and a no-Node-globals VM.
- [[Observability]]: hash-chained JSONL audit log, OpenTelemetry bridge.
- Published CC-BY-4.0 datasets ([on Hugging Face](https://huggingface.co/datasets/promptprotection/agent-security-datasets)): 130 regex-evading attacks, 155 trigger-word benign prompts, 135 agent tool-call flows (35 multi-step: memory, sub-agent, split identifier, approval swap, tool drift, loop and depth budgets).

## Start here

- [[Getting Started]]: install and the first three functions
- [[Tool-Call Guard]]: the part that is new in 3.x
- [[API Reference]]: every exported function and option, by subpath
- [[Threat Categories]]: what each rule category detects
- [[Agentic AI and MCP]]: spotlighting, canaries, MCP server, Vercel middleware
- [[Framework Integrations]]: Express, Next.js, React, Claude and OpenAI adapters
- [[Benchmark]]: the numbers and how they are measured
- [[FAQ]]

## Honest scope

The guard cannot see a flow through the model's hidden state, a paraphrase that shares no identifiers with its source, or a source you never registered. The rules over-defend on text *about* security (19.4% false positives on the hard-negative set) and miss attacks written to avoid canonical phrases (14.6% recall on that set). Both numbers are CI gates at their current baseline and can only move down. Use the library as one layer next to least-privilege tool access and human approval for consequential actions.

MIT licensed. Node.js 20 or newer, Bun, Deno, edge runtimes and modern browsers.
