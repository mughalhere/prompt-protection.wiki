# Observability

Two sinks ship with 3.1, both usable as the `logger` option of `analyzePrompt`, `analyzeOutput` and `createGuard`. Neither carries prompt or argument text unless you ask for it.

## Audit log

```ts
import { createAuditLog, replayAuditLog } from 'prompt-protection/audit';

const audit = createAuditLog({ sink: (line) => appendFile('decisions.jsonl', line + '\n'), runId });
analyzePrompt(text, { logger: audit });
guard = createGuard({ logger: audit });

await audit.flush();
const { valid, brokenAt } = await replayAuditLog(await readFile('decisions.jsonl', 'utf8'));
```

One JSON record per decision: sequence number, timestamp, type, action, score, severity, categories, rule ids, and for tool calls the tool name, call id, policy, reasons, sink and value-free flow summaries. Records form a SHA-256 hash chain (`prevHash`, `hash`); `replayAuditLog` re-verifies every record and every link and reports the first `seq` that fails. Content is stored as a digest and length by default (`redact: 'hash'`); `'preview'` stores a truncated excerpt, `'none'` omits it.

## OpenTelemetry

```ts
import { createOtelLogger } from 'prompt-protection/otel';   // optional @opentelemetry/api peer

const logger = await createOtelLogger();       // or { api, tracerName, spanMode, meter }
analyzePrompt(text, { logger });
```

Each decision becomes a `prompt-protection.decision` event on the active span, or a child span with error status on a block when no span is active, plus an increment on the `pp.decisions` counter. Attributes: `pp.decision`, `pp.direction`, `pp.score`, `pp.severity`, `pp.policy`, `pp.reasons`, `pp.sink`, `pp.flows`, `pp.tool.name`, `pp.tool.call_id`, `pp.rule_ids`, `pp.categories`, `pp.rules_version`, `pp.error`.

## Plain events

Any object with `log(event)` works. `ProtectionEvent` carries the fields above; `includeContent: true` adds a truncated preview. A logger may also implement `logWithContent(event, content)` to receive the raw scanned text and hash it itself, which is how the audit log avoids raw text ever reaching `log()`.
