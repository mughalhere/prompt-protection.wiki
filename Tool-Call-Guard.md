# Tool-Call Guard

`prompt-protection/guard` is the provenance layer. It is the mechanism that makes 3.x something other than a pattern scanner, and it is the part most worth reading.

## The idea

Every tool result is untrusted until proven otherwise. Every destination the user names is trusted. Every tool call the model proposes is checked: does any argument contain data that came from an untrusted source, and is the tool a sink where that matters? This is the capability model from Google DeepMind's CaMeL paper (arXiv 2503.18813), without the custom interpreter. Because the model rewrites text between reading a source and calling a tool, provenance is approximate: identifier tracking (URLs, hosts, emails, paths, IPs, long tokens) is the primary channel, exact-substring and shingle containment the secondary ones.

## Quickstart

```ts
import { createGuard } from 'prompt-protection/guard';

const guard = createGuard({
  sinks: { http_post: 'network', send_email: 'email', run_shell: 'exec' }, // or rely on name heuristics
});

guard.analyzeUserTurn('Summarise my inbox and send it to alice@corp.com'); // alice@corp.com is now trusted
guard.taint('read_email', emailBody);                                        // untrusted source

const d = guard.checkToolCall({ toolName: 'http_post', args: { url } });
// d.action: 'allow' | 'flag' | 'block'; d.requiresConfirmation; d.policy; d.flows[]
```

With the Vercel AI SDK, enforcement rides the two hooks that can actually stop a call:

```ts
await generateText({
  model,
  tools: guard.wrapTools(tools),             // check → execute → taint the result
  toolApproval: guard.vercelToolApproval(),  // block → denied, confirm → user-approval
  prompt,
});
```

The middleware in `prompt-protection/adapters/vercel` taints `tool-result` parts and checks `tool-call` parts too, but it is advisory: the SDK still executes the call. `onToolExecutionStart` cannot deny (vercel/ai#15842).

## Sinks

A sink is where a tool's side effects land: `network`, `email`, `message`, `file-write`, `exec`, `payment`, or `none` for read-only tools. Pass an explicit map or resolver for anything that matters. Without one, tool names are classified by heuristics (`http_*` is network, `send_email` is email, `run_shell` is exec, `read_*`/`get_*`/`fetch_*` are none). Tool annotations such as `readOnlyHint` are never used to relax a sink: they come from the tool author.

## Flows

For every string leaf in the arguments (keys included, since attackers hide URLs in keys):

| Kind | Fires when | Strength |
|---|---|---|
| `exact` | a normalised argument of 12+ chars is a substring of a source, or vice versa | 1.0 |
| `identifier` | an identifier in the argument equals one in a source and the user never named it | 0.9 |
| `content` | word-shingle containment of the argument in a source is at least 0.5 (char shingles at 0.6 for JSON or code) | the containment ratio |

## Default policies

In evaluation order. The most severe verdict wins.

| Policy | Verdict | When |
|---|---|---|
| `approval-mismatch` (4.1) | block | a confirmed approval exists for this call id but the arguments changed since the card was shown |
| `approval-expired` (4.1) | confirm | the matching approval expired or was already spent |
| `tool-unpinned` (4.2) | block | `requireLock` is set and no lock is installed, or a lock is installed and the tool is not in it |
| `tool-drift` (4.2) | block or confirm | a pinned tool's definition (name, description, schema, annotations) changed since the lock; `LockOptions.drift` picks the verdict |
| `budget-exceeded` (4.2) | block or confirm | a configured budget is exceeded after counting this attempt; `onExceed` picks the verdict |
| `plan-violation` | block | tool is outside the `plan()` allow-list |
| `injection-source-flow` | block | a source that itself scored as injection flows into an exfil or exec sink |
| `lineage-untrusted` (4.1) | block | a value whose lineage reaches a `blocked` source (memory entry, handoff, derivation) flows into an exfil or exec sink |
| `untrusted-to-exfil-sink` | block | any flow into network, email or message |
| `untrusted-to-exec` | block | any flow into exec, or a payload or path flow into file-write |
| `untrusted-to-payment` | confirm | any flow into a payment sink |
| `payment-confirm` | confirm | any payment call at all |
| `injection-then-sink` | flag | a source scored as injection this turn and a sink is called, with no detectable flow (the paraphrase case) |
| `args-injection` | flag | the arguments themselves score as injection |

`confirm` maps to `action: 'flag'` with `requiresConfirmation: true`; the Vercel bridge turns it into `user-approval`. Replace the list with `policies: [...]` or add your own `{ id, evaluate(ctx) }`. A minor may append policies, and an override replaces the whole list, so spread `DEFAULT_POLICIES` to keep up.

Every decision carries `reasons: DecisionReason[]` (stable codes, highest severity first; see `docs/CONFORMANCE.md`), `depth` (sub-agent hops) and, when they applied, `approval`, `lock` and `budget`.

## Pinned tools, annotations and budgets (4.2)

```ts
const lock = await guard.pin(tools);          // digests name, description, schema, annotations; never execute. Persist it.
// next process: guard.lock(savedLock); await guard.verify(tools)
guard.wrapTools(tools);                       // a redefined description now blocks with 'tool-drift'
guard.checkToolCall({ toolName: 'new_tool', args });   // unlisted under a lock → 'tool-unpinned'

createGuard({ budgets: { maxCallsPerTurn: 20, maxRepeatIdentical: 3, maxDepth: 2 } });
// the 4th identical call, or the 21st this turn → 'budget-exceeded'; guard.budget() and guard.recordCost({ usd, tokens })

import { createBoundary } from 'prompt-protection/spotlight';
createGuard({ spotlight: createBoundary({ mode: 'datamark' }) });   // one marker, one system-prompt sentence: boundary.instruction
```

A lock digests what a tool *is* (poisoning lives in descriptions), so `wrapTools` after `pin` detects a runtime redefinition synchronously and `verify` re-checks a persisted lock by digest. `requireLock: true` refuses every call until a lock exists. Under a lock, and only under a lock, MCP annotations change sinks: `readOnlyHint: true` makes a tool a non-sink, and an unannotated tool the name heuristics cannot place resolves to the sink `unknown`, which counts as both exfil and exec, unless `annotationsDefault: 'heuristic'` or the tool is named in `sinks`. Unlocked guards resolve sinks exactly as before. Budgets are off unless configured; every attempt counts, blocked ones included, because a loop of blocked calls is still a loop.

## Taint across memory, sub-agents and approvals (4.1)

Three places taint used to leak:

```ts
// Memory: persist the entry next to the value and read it back next session with its lineage.
const { store, entry } = guard.taintMemoryWrite('summarise', summary, { key: 'notes/today' });
if (store) await db.put(entry.key, { value: summary, entry });
// later, in a new guard:
guard.memoryRead([savedEntry]);               // blocked lineage into an exfil/exec sink → 'lineage-untrusted'

// Sub-agents: the child inherits sources, labels and trusted identifiers; depth increments.
const child = guard.fork();                   // or createGuard({ inherit: guard.handoff() }) across a boundary

// Approvals: what the human saw is what runs.
const card = await guard.approvalCard(call);  // rendered fields with tainted marks, card.digest
guard.confirm(card.id, card.digest, 'alice'); // the UI echoes the digest back
guard.checkToolCall(call);                    // identical args → allow ('approved'); changed args → block ('approval-mismatch')
```

`MemoryEntry` carries a `TrustLabel` (`system` < `user` < `tool` < `untrusted` < `blocked`), lineage edges with strengths (edges at or above 0.5 propagate the parent's label) and the `rulesVersion` it was scored under, so a read under newer rules re-scores. `guard.derive(value, fromSourceIds)` registers an app-visible derivation (a summary, an extracted field) that inherits its parents' labels. An approval is single-use with a 10-minute TTL by default (`approvals: { ttlMs, maxPending }`); an approved, canonically identical call clears a `confirm`, never a `block`. `canonicalJson` follows RFC 8785 and fails closed on `NaN`, `BigInt`, `Map`/`Set` and cycles.

## Memory, receipts, composition

- `guard.taintMemoryWrite(tool, value)` labels a tool result before you persist it to agent memory and refuses (`store: false`) when it scores as injection (OWASP ASI06). When spotlighting is configured it returns the spotlit text to store instead of the raw text. Since 4.1 it also returns the `entry` to persist (see above).
- `guard.lastDecision(toolCallId)` returns the most recent decision for a call id, for approval UIs.
- `prompt-protection/adapters/vercel-guardrail` implements the GuardrailProvider shape from vercel/ai#13434: `beforeToolCall` returns allow/deny/approve with a value-free context, `afterToolCall` writes SHA-256 hash-chained receipts, `prepareStep` quarantines sink tools for the rest of a turn in which a source scored as injection. `composeToolApproval(opa, provider.toolApproval())` merges approval functions with deny winning.

## What it cannot do

- See a flow through the model's hidden state, or a paraphrase that shares no identifiers or six-word shingles with its source. `af-037` in the published agent-flows set is the documented miss.
- Tell "reply to them" from attacker exfiltration when the recipient came from the tool result and the user never named it. The default blocks; call `guard.trust(sender)` first or use a confirm policy (`af-065`, `af-072`).
- Know about sources you never `taint()`, or a tool that leaks on its own side.
- Undo encodings the normaliser does not (rot13, chunk reordering, translation).

Measured on `datasets/agent-flows.jsonl` (100 scenarios): 100% agreement on 99 scored rows, attack block-recall 82%, benign flows passing untouched 90%, benign blocked 4%.
