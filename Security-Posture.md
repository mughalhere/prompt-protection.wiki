# Security Posture

What the library proves about itself, and where to look.

## Fails closed

Any internal throw (a rule, a policy, a sink resolver, a classifier adapter) yields `block` with a synthetic `internal-error` match and `result.error` set. The logger receives the event with `error`. `failMode: 'open'` opts a call into pass-through with the error still reported. A logger that throws never changes a verdict. Async LLM adapters propagate their failure so nothing passes, unless `failMode: 'open'`.

| Fault | default | `failMode: 'open'` |
|---|---|---|
| rule or allowlist regex throws | block, rule `internal-error` | allow, `error` set |
| guard policy throws | block, `policy` is the faulty policy id | policy skipped |
| sink resolver throws | block, `policy: 'internal-error'` | allow, `error` set |
| LLM adapter throws | rejects | sync verdict stands |
| logger throws | verdict unchanged, `onLoggerError` called | same |

## Regex safety

Every regex the library runs on untrusted text, 149 at 4.1.0, is fuzzed with [`recheck`](https://makenowjust-labs.github.io/recheck/) in CI (`npm run test:redos`). A `vulnerable` verdict fails the build; `unknown` passes only through a justified allowlist entry. The first run found 28 polynomial patterns in 3.0.0 (two quartic) and one more once the fuzzer had time. All 29 were rewritten to linear forms and no benchmark number moved. The allowlist is empty.

## No telemetry, no dependencies

The published package has zero runtime dependencies. All eight peers (`@anthropic-ai/sdk`, `openai`, `express`, `react`, `@modelcontextprotocol/sdk`, `ai`, `yaml`, `@opentelemetry/api`) are optional and loaded by lazy `import()` only inside the module that needs them. The bundles make no network calls and read no environment: `grep -rE "fetch\(|XMLHttpRequest|sendBeacon" dist/` returns nothing, and CI evaluates `dist/lite.js`, `dist/guard/index.js`, `dist/index.js` and `dist/canary/index.js` inside a `vm` context that has no `process`, `Buffer`, `require`, `setTimeout` or `fetch`.

## Runtime matrix

| Runtime | Proof |
|---|---|
| Node 20 / 22 / 24 | full test suite and bench gate |
| Bun | `bun scripts/compat/smoke.mjs` |
| Deno 2 | `deno run --allow-read scripts/compat/smoke.mjs` |
| Edge / browser | the no-Node-globals VM evaluation above |

## Supply chain

npm trusted publishing with provenance attestations, and a CycloneDX SBOM attached to every GitHub release. Rule packs are pinned: `RULES_VERSION` (exported from the root) changes whenever any rule id, pattern, weight or precision changes, and a digest test fails if a rule changes without it.

## Reporting

Bypasses and false-positive regressions go through a private GitHub security advisory: https://github.com/mughalhere/prompt-protection/security/advisories/new. Include the exact input, the `analyzePrompt()` or `checkToolCall()` output, and the category you think it belongs to. The full threat model is in `docs/THREAT_MODEL.md` in the repository.
